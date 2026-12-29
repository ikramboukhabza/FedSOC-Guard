### Alerte confirmée | fenêtre test #13 | vérité : anomalie
**Décision : ALERTE** | priorité **MOYENNE** | p(anomalie)=0.97, confiance=0.97, incertitude MC=0.01
- Événements clés : [HDFS] Unexpected error trying to delete block <*> BlockInfo not found in volumeMap. (pos 18) ; [HDFS] BLOCK* NameSystem.allocateBlock: <*> <*> (pos 3) ; [HDFS] BLOCK* NameSystem.delete: <*> is added to invalidSet of <*> (pos 13)
- ATT&CK : aucune technique au-dessus du seuil de similarité
- Actions : Aucune technique ATT&CK au-dessus du seuil de similarité : anomalie probablement opérationnelle, investigation manuelle.
- Trace de l'agent : detect → decide → explain → retrieve → recommend

### Alerte confirmée | fenêtre test #60 | vérité : anomalie
**Décision : ALERTE** | priorité **MOYENNE** | p(anomalie)=0.99, confiance=0.99, incertitude MC=0.01
- Événements clés : [HDFS] BLOCK* ask <*> to replicate <*> to datanode(s) <*> (pos 13) ; [HDFS] BLOCK* NameSystem.allocateBlock: <*> <*> (pos 2) ; [HDFS] Receiving block <*> src: <*> dest: <*> (pos 15)
- ATT&CK : aucune technique au-dessus du seuil de similarité
- Actions : Aucune technique ATT&CK au-dessus du seuil de similarité : anomalie probablement opérationnelle, investigation manuelle.
- Trace de l'agent : detect → decide → explain → retrieve → recommend

### Alerte confirmée | fenêtre test #66 | vérité : anomalie
**Décision : ALERTE** | priorité **MOYENNE** | p(anomalie)=1.00, confiance=1.00, incertitude MC=0.00
- Événements clés : [HDFS] BLOCK* NameSystem.allocateBlock: <*> <*> (pos 0) ; ? (pos 5) ; ? (pos 7)
- ATT&CK : aucune technique au-dessus du seuil de similarité
- Actions : Aucune technique ATT&CK au-dessus du seuil de similarité : anomalie probablement opérationnelle, investigation manuelle.
- Trace de l'agent : detect → decide → explain → retrieve → recommend

### Cas incertain | fenêtre test #3563 | vérité : anomalie
**Décision : ABSTENTION (escalade analyste)** | priorité **A QUALIFIER** | p(anomalie)=0.53, confiance=0.53, incertitude MC=0.24
- Événements clés : [Thunderbird] <*> EVAPI_process_local_mad failed, return code = <*> (Fatal error (Local Catastrophic Error)) (pos 0) ; [Thunderbird] <*> iomem = no (pos 14) ; [Thunderbird] <*> map_list = <*> (pos 15)
- ATT&CK : aucune technique au-dessus du seuil de similarité
- Actions : Aucune technique ATT&CK au-dessus du seuil de similarité : anomalie probablement opérationnelle, investigation manuelle.
- Trace de l'agent : detect → decide → explain → retrieve → recommend

### Cas incertain | fenêtre test #952 | vérité : anomalie
**Décision : ABSTENTION (escalade analyste)** | priorité **A QUALIFIER** | p(anomalie)=0.53, confiance=0.53, incertitude MC=0.29
- Événements clés : [HDFS] BLOCK* NameSystem.allocateBlock: <*> <*> (pos 2) ; [HDFS] Receiving empty packet for block <*> (pos 10) ; [HDFS] Receiving empty packet for block <*> (pos 7)
- ATT&CK : aucune technique au-dessus du seuil de similarité
- Actions : Aucune technique ATT&CK au-dessus du seuil de similarité : anomalie probablement opérationnelle, investigation manuelle.
- Trace de l'agent : detect → decide → explain → retrieve → recommend

### Fenêtre normale | fenêtre test #0 | vérité : normal
**Décision : NORMAL** | priorité **BASSE** | p(anomalie)=0.01, confiance=0.99, incertitude MC=0.01
- Actions : Aucune action.
- Trace de l'agent : detect → decide → recommend
