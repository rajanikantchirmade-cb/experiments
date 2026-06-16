# experiments
Experiments 

```plantuml
top to bottom direction

skinparam packageBackgroundColor #F0F4FF
skinparam componentBackgroundColor #FFFFFF
skinparam componentBorderColor #555
skinparam packageBorderColor #777
skinparam arrowColor #333
skinparam noteBackgroundColor #FFFDE7
skinparam noteBorderColor #aaa

' ═══════════════════════════════════════════════════════════
'  LAYER 1 — PRODUCER (Active Node)
' ═══════════════════════════════════════════════════════════
package "PRODUCER  —  Active Node" as PROD #E8F0FE {

    package "VBucket  Active" as VB_A #D6E4FF {

        package "CheckpointManager" as CM #C2D4FF {

            package "Checkpoint  id=4   CLOSED" as CHK4 #FFE0B2 {
                component " [e] ▶ [cs:99] ▶ [a:100] ▶ [b:101] ▶ [ce:101] " as CHK4_ITEMS
            }

            package "Checkpoint  id=5   OPEN" as CHK5 #C8E6C9 {
                component " [e] ▶ [cs:102] ▶ [a:201] ▶ [b:202] ▶ [c:203] " as CHK5_ITEMS
            }

            component "persistence-cursor  →  b:202" as PCUR #90CAF9
            component "dcp-cursor  →  a:201"         as DCPCUR #FFAB91

            PCUR   ..> CHK5_ITEMS : points to b:202
            DCPCUR ..> CHK5_ITEMS : points to a:201
        }
    }

    package "DcpProducer" as DP #D1ECF1 {

        package "BufferLog" as BL #B2EBF2 {
            component "max  = 20 MB\nout  =  8 MB\nstate = SpaceAvailable" as BLOG
        }

        package "VBReadyQueue" as VRQ_PKG #B2EBF2 {
            component "[ vb:0,  vb:3 ]" as VRQ
        }

        package "ActiveStream   vb:0   state=InMemory" as AS #80DEEA {
            component "cursor          → chk-5 / a:201\nlastSentSeqno   = 201\nlastReadSeqno   = 203" as AS_META

            package "readyQ" as RQ #E0F7FA {
                component "SnapshotMarker  { 201 → 203,  CHK | MEM }" as RQ_SM
                component "MutationResponse  { a : 201 }" as RQ_M1
                component "MutationResponse  { b : 202 }" as RQ_M2
                component "MutationResponse  { c : 203 }" as RQ_M3
                RQ_SM -[hidden]down-> RQ_M1
                RQ_M1 -[hidden]down-> RQ_M2
                RQ_M2 -[hidden]down-> RQ_M3
            }
        }
    }

    package "CheckpointProcessorTask   (AuxIO)" as CPT_PKG #F3E5F5 {
        component "populateReadyQ()\ngetNextItemsForDcp(cursor)\nprocessItemsInner()" as CPT
    }

    ' Internal producer wiring
    DCPCUR  --> CPT       : triggers\npopulateReadyQ()
    CPT     --> RQ_SM     : chk_start → SnapshotMarker\n+ snapshot range
    CPT     --> RQ_M1     : mutation  → MutationResponse
    CPT     --> RQ_M2     : mutation  → MutationResponse
    CPT     --> RQ_M3     : mutation  → MutationResponse
}

' ═══════════════════════════════════════════════════════════
'  LAYER 2 — DCP WIRE
' ═══════════════════════════════════════════════════════════
package "DCP Wire   (TCP Connection)" as WIRE #FFFFF0 {

    component "──►  DCP_SNAPSHOT_MARKER   { snap_start=201,  snap_end=203,  flags=CHK|MEM }" as W_SM  #FFF9C4
    component "──►  DCP_MUTATION          { key=a,  seq=201,  val=v1,  cas=.. }"             as W_M1  #FFF9C4
    component "──►  DCP_MUTATION          { key=b,  seq=202,  val=v2,  cas=.. }"             as W_M2  #FFF9C4
    component "──►  DCP_MUTATION          { key=c,  seq=203,  val=v3,  cas=.. }"             as W_M3  #FFF9C4
    component "◄──  DCP_BUFFER_ACK        { freed_bytes = 10 MB }"                           as W_ACK #FFCCBC

    W_SM  -[hidden]down-> W_M1
    W_M1  -[hidden]down-> W_M2
    W_M2  -[hidden]down-> W_M3
    W_M3  -[hidden]down-> W_ACK
}

' ═══════════════════════════════════════════════════════════
'  LAYER 3 — CONSUMER (Replica Node)
' ═══════════════════════════════════════════════════════════
package "CONSUMER  —  Replica Node" as CONS #FFF3E0 {

    package "DcpConsumer" as DC #FFE0B2 {

        package "FlowControl" as FC_PKG #FFCCBC {
            component "freedBytes    = 10 MB\nackThreshold  = 10 MB  (50% of 20 MB)\n→  send DCP_BUFFER_ACK" as FC
        }

        package "PassiveStream   vb:0   state=Reading" as PS_PKG #FFD54F {
            component "cur_snapshot_start  =  201\ncur_snapshot_end    =  203\ntype  =  Memory" as PS
        }
    }

    package "VBucket  Replica" as VB_R #DCEDC8 {
        component "setWithMeta( a, v1, seq:201 )  →  CheckpointManager::queueDirty()" as SWM1
        component "setWithMeta( b, v2, seq:202 )  →  CheckpointManager::queueDirty()" as SWM2
        component "setWithMeta( c, v3, seq:203 )  →  CheckpointManager::queueDirty()" as SWM3
        SWM1 -[hidden]down-> SWM2
        SWM2 -[hidden]down-> SWM3
    }
}

' ═══════════════════════════════════════════════════════════
'  CROSS-LAYER ARROWS  — Producer → Wire (downward)
' ═══════════════════════════════════════════════════════════
RQ_SM -down-> W_SM  : step()\nbufferLogInsert(size)
RQ_M1 -down-> W_M1
RQ_M2 -down-> W_M2
RQ_M3 -down-> W_M3

' ═══════════════════════════════════════════════════════════
'  CROSS-LAYER ARROWS  — Wire → Consumer (downward)
' ═══════════════════════════════════════════════════════════
W_SM  -down-> PS   : processMarker()\nupdate snapshot range
W_M1  -down-> SWM1 : processMessageInner()\nfreedBytes += size
W_M2  -down-> SWM2
W_M3  -down-> SWM3

' ═══════════════════════════════════════════════════════════
'  ACK PATH — Consumer → Wire → Producer (upward)
' ═══════════════════════════════════════════════════════════
FC    -up-> W_ACK : freedBytes > ackThreshold
W_ACK -up-> BLOG  : log.acknowledge(10 MB)\nbytesOutstanding -= 10 MB\nif paused → unpause

@enduml
```

