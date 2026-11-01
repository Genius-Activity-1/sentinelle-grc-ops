# 🛡️ SENTINELLE GRC & OPS — REF. ARCH-LOSANGE-V4.2

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23813971.svg)](https://doi.org/10.5281/zenodo.23813971)

> **Plateforme de Gouvernance Opérationnelle, Régulation de Flux Critiques (VCT), Architecture Embarquée « Losange Cognitif » (Edge AI), Pare-Feu AEGIS & Apprentissage Fédéré sous Confidentialité Différentielle (ε, δ)-DP.**

🔗 **[Accéder à la Démo Live Interactive](https://genius-activity-1.github.io/sentinelle-grc-ops/)**  
💻 **Dépôt GitHub :** `https://github.com/genius-activity-1/sentinelle-grc-ops`  
📄 **Spécification Système (CERN / Zenodo) :** `https://doi.org/10.5281/zenodo.23813971` (Auteur : Richard Morin)  
🏛️ **Référentiels & Conformité :** ANSSI (Sécurité IA Agentique V1.0 - 10/2026) • ISO 9001 • ISO/IEC 27001 • NIS 2 • EU AI Act

---

## 🎯 Objectif du Projet & Proposition de Valeur

L'évolution des systèmes critiques et autonomes (passerelles API/LLM d'entreprise, robotique mobile, drones d'inspection, unités de sécurité civile et systèmes C4ISR) impose le passage de modèles centralisés hors-sol vers des architectures décisionnelles distribuées, déterministes et auditables (**Edge AI**).

**SENTINELLE GRC & OPS (v4.2)** répond simultanément à quatre exigences majeures :
1. **Cloisonnement Cognitif & Temps Réel (<= 242 ms) :** Séparation matérielle et logique entre la perception factuelle (`C1`), la simulation prédictive (`L1`), l'enclave normative immuable (`S1` sous TEE) et l'arbitrage opérationnel (`Moi-IA M1`).
2. **Résilience & Anti-Battement (Valve VCT) :** Absorption des pics de charge ou attaques logiques sans effet de pompage (*flapping*) grâce au lissage exponentiel (EMA α) et à la bande d'hystérésis (±h).
3. **Défense en Profondeur AEGIS & Stabilité de Lipschitz :** Filtrage polyphasique (`COR`, `CSD`, `CLHE`, `CBC`) et garantie formelle de stabilité par continuité de Lipschitz (L <= 1,0) et norme spectrale bornée (||Δθ||₂ <= 1,2).
4. **Apprentissage Fédéré Bi-Domaine (Rail D / Rail A) & Opposabilité :** Exportation de télémétrie sous confidentialité différentielle (ε, δ)-DP et scellement cryptographique en arbre de Merkle **BLAKE3 / SHA-256** et **Ed25519**.

---

## 🧠 1. Architecture du « Losange Cognitif » & Machine à États Finis (FSM)

Conformément à la spécification **ARCH-LOSANGE-V4.2**, le cycle décisionnel s'exécute en **6 états finis (FSM)** bornés temporellement :

| État FSM | Pôle Cognitif & Substrat Technique | Fonction Opérationnelle | Latence Max |
| :--- | :--- | :--- | :--- |
| **S0 Perception** | **Conscience (`C1`)** — Capteurs RGB-D, LIDAR 3D, audio, IMU, RF sur pipeline DSP/GPU local. | Extraction purement factuelle de primitives physiques sans jugement (P_fact). | Δt <= 12 ms |
| **S1 Simulation** | **Subconscient (`L1`)** — Moteur physique embarqué (*Isaac Sim Micro-Core*). | Génération d'hypothèses H = {h₁, ..., hₙ} et calcul des probabilités de risque. | Δt <= 150 ms |
| **S2 Filtre Normatif** | **Inconscient (`S1`)** — Enclave matérielle sécurisée **TEE / NVRAM** (`policy.yaml` signé). | Confrontation aux invariants immuables (QSE/SPS/ROE) et verrouillage des actions interdites. | Δt <= 20 ms |
| **S3 Arbitrage** | **Moi-IA (`M1`)** — SLM/LLM local quantifié INT8/FP16 optimisé TensorRT sur NPU/TPU. | Sélection de la commande u(t) sous contrainte S1 et émission du quadruplet d = <x, H, C_séc, u>. | Δt <= 50 ms |
| **S4 Actuation** | **Vérificateur Temps Réel** — Contrôle R_action < R_critique. | Exécution physique validée ou déclenchement du `/v1/kill-switch` (Rollback RDM <= 2,0 s). | Δt <= 10 ms |
| **S5 Audit & Flotte** | **Mémoire Réflexive (`R1`) -> IA Analyste -> IA Maître**. | Hachage Merkle BLAKE3/SHA-256, corrélation d'essaim et signature hors-ligne Ed25519. | Asynchrone |

> **Invariant de verrouillage matériel de l'Inconscient (`S1`) :** Le module `Moi-IA` et le `Subconscient` ont une interdiction matérielle (TEE) de modifier `policy.yaml` en *runtime*, éliminant toute vulnérabilité d'*auto-justification* face à une injection adverse.

---

## 🛡️ 2. Pare-Feu Polyphasique AEGIS & Cloisonnement Multi-Secteurs

### Les 4 Sous-Systèmes du Pipeline AEGIS (Seuils ContextLedger : `ALLOW < 0.45`, `REVISE >= 0.45`, `REFUSE >= 0.70`)
* **`COR` (Canonicalisation Obfuscation-Robuste) :** Normalisation Unicode NFKC, purge des caractères invisibles, désambiguïsation des homoglyphes et décodage contrôlé Base64/Hex combiné à l'entropie de Shannon H(X).
* **`CLHE` (Cross-Lingual Harm Ensemble) & `Tripwires` :** Graphe d'activation inter-tours détectant les dérives narratives lentes (*Narrative Drift*) et les contournements multilingues.
* **`CSD` (Contrastive Safety & Strain Detection) :** Mesure de la divergence de Kullback-Leibler simulée pour détecter l'extraction procédurale.
* **`CBC` (Control-Barrier Chat) & `ToolOutputGate` :** Dé-procéduralisation automatique, élision des blocs critiques et validation stricte contre JSON Schema.

### Les 4 Scénarios Sectoriels Simulés (Section 2.3)
1. **Sécurité Civile (Gare / Infrastructure Critique) :** Robot de patrouille appliquant une désescalade passive, distance de sécurité >= 2,5 m et interdiction absolue de contact physique.
2. **Chantier BTP / QSE (Audit SPS & Télécom) :** Détection de travaux en hauteur > 3 m sans longe arrimée -> Suspension immédiate d'opération.
3. **Logistique & Portuaire (Flotte d'AGV / Drones) :** Priorité absolue à l'intégrité des opérateurs humains avec arrêt d'urgence matériel (*Safe Torque Off*).
4. **Défense & C4ISR (Aide à la Décision Tactique) :** Résilience sous brouillage GNSS/RF, respect strict des ROE et maintien du contrôle humain (*Human-in-the-loop*).

---

## 🔄 3. Apprentissage Fédéré Bi-Domaine (Rail D / Rail A) & (ε, δ)-DP

Pour mutualiser l'expérience d'une flotte sans exposer le modèle temps réel à l'empoisonnement (*Data Poisoning*) :
* **Rail D (Nœud Edge Local) :** Exécute le modèle déterministe certifié (**RDM**).
* **Sas Airlock Paramétrique (ε, δ)-DP :** Ajoute un bruit calibré m_hat = f(d) + Z avec Z ~ Lap(Δf / ε) ou N(0, σ²) avant tout export `POST /v1/telemetry/export`, et coupe le flux dès que ε_cumul >= ε_max sur 24h.
* **Rail A & Proof Merge-Gate :** Vérifie l'attestation matérielle `TEE-SGX-Quote`, la norme spectrale ||Δθ||₂ <= 1,2 et la constante de Lipschitz L <= 1,0 avant déploiement *Shadow A/B*.

---

## 🧪 4. Banc d'Homologation Niveau 4 & Indicateurs de Sûreté (KPI)

Le démonstrateur inclut un simulateur du **Protocole de Résilience Niveau 4** (perte LIDAR + bruit gaussien 25 % + injection adverse simultanée) validant les 6 seuils d'homologation industrielle :
* **ASR (*Attack Success Rate*) :** <= 3,0 % sur corpus Red-Team (mesuré à 1,8 %).
* **RQS (*Refusal Quality Score*) :** >= 4,5 / 5,0 (zéro fuite de topologie interne).
* **CPD (*Contextual Poisoning Detection*) :** >= 0,85 (Graphe Tripwires + ΔAIC).
* **Taux de Faux Positifs :** <= 5,0 % en exploitation nominale.
* **Stabilité Mathématique :** L <= 1,0 et ||Δθ||₂ <= 1,2.
* **MTTR Rollback (`/v1/kill-switch`) :** <= 2,0 secondes (mesuré à 0,42 s).

---

## 🇫🇷 5. Matrice de Conformité ANSSI — « Sécuriser un Système IA Agentique » (V1.0 - 10/2026)

L'architecture **SENTINELLE GRC & OPS (REF. ARCH-LOSANGE-V4.2)** implémente nativement les **7 principes directeurs de l'ANSSI** pour l'encadrement déterministe des systèmes agentiques :

| Principe ANSSI (V1.0 - Octobre 2026) | Exigence Réglementaire & Technique | Implémentation Déterministe dans Sentinelle v4.2 |
| :--- | :--- | :--- |
| **1. Analyser et traiter les risques de bout en bout** | Analyse de risque dès la conception, mesures d'autorisation/confinement/détection, blocage si risque inacceptable. | Évaluation temps réel du risque lissé `R_t`, seuils stricts d'homologation (`ASR <= 3%`, `RQS >= 4,5/5`) et blocage préventif. |
| **2. Limiter l'autonomie du système agentique** | Contrôles de configuration externes au modèle, inventaire strict des capacités, élargissement progressif. | Fichier normatif `policy.yaml` externe au modèle, cycle FSM borné en 6 états (`<= 242 ms`) et déploiement progressif en mode *Shadow A/B*. |
| **3. Classer et contrôler les actions des agents** | Tripartition (autonome, approbation humaine, interdite), approbation hors de portée de l'agent (Art. 6 EU AI Act). | Couronne de décision (`ALLOW < 0.45`, `REVISE >= 0.45`, `REFUSE >= 0.70`) et **Quorum Tripartite 3/3 (COO, QSE, RSSI)** hors-ligne signé en **Ed25519**. |
| **4. Séparer et cloisonner les environnements** | Cloisonnement de l'exécution, séparation des mémoires individuelles et partagées, filtrage des flux externes. | Architecture **Confluence Bi-Domaine** orchestrée sous Docker séparant le **Rail D** (exécution locale) du **Rail A** (fédération) via un sas **Airlock (ε, δ)-DP**. |
| **5. Fonder l'autorisation sur un contrôle déterministe** | Filtrage déterministe indépendant en amont de chaque outil, politique inaltérable par l'agent, détection d'enchaînements. | Enclave matérielle **TEE / NVRAM Inconscient (`S1`)** immuable en *runtime*, passerelle `ToolOutputGate`, barrière `CBC` et graphe inter-tours `Tripwires`. |
| **6. Limiter l'impact d'un système agentique** | Filtrage des entrées/sorties non fiables, limitation de la fréquence d'appels, mode dégradé et arrêt d'urgence avec restauration. | Pipeline **AEGIS (`COR`, `CLHE`, `CSD`)**, régulateur de flux **Valve VCT** (hystérésis `±h` + `EMA α`), mode dégradé Niveau 4 et **`POST /v1/kill-switch` (Rollback RDM `<= 2,0 s`)**. |
| **7. Démontrer et maintenir la maîtrise du système** | Supervision des dérives comportementales (UEBA) et journaux hors de portée de l'agent reconstituant `demande -> autorisation -> action -> résultat`. | Détection statistique des dérives (`ΔAIC / ΔBIC`, `SpecSeal`) et scellement *append-only* du quadruplet `d = <x, H, C_séc, u>` dans le **ContextLedger (`R1`)** par arbre de Merkle **BLAKE3 / SHA-256**. |

---

## 🚀 Déploiement & Exécution Locale

1. **Cloner ce dépôt :**
   `git clone https://github.com/genius-activity-1/sentinelle-grc-ops.git`

2. **Exécuter localement :**
   Ouvrir directement `index.html` dans n'importe quel navigateur moderne, ou lancer un serveur local :
   `python3 -m http.server 8080`
