# SENTINELLE GRC & OPS — v5.2 (SpecSeal, Sas CBC, SIEM, Ablation & Double Rail)

> **Démonstrateur interactif autonome de gouvernance déterministe pour agents IA et flux critiques : Mode Crash-Test & ablation active à 5 couches, scellement `SpecSeal`, projection d'assainissement `CBC`, régulation bidirectionnelle VCT ($\pi = \pm 1$, $\text{EMA} \pm h$), garde mémoire `LTM`, Double Rail (`Rail D / Rail A`) à budget $\epsilon\text{-DP}$ monotone, preuve SHA-256 vérifiable par WebCrypto et exports SOC/SIEM (`.cef` / `.jsonl`).**

* **Démo Live Interactive :** <https://genius-activity-1.github.io/sentinelle-grc-ops/>
* **Dépôt GitHub :** `https://github.com/genius-activity-1/sentinelle-grc-ops`
* **Architecture de référence :** *Losange Cognitif* (`ARCH-LOSANGE-V4.2` — Pôles `C1 / L1 / S1 / M1 / R1`)
* **Auteur :** Richard Morin — Licence Apache 2.0

---

## Contexte & Actualité Réglementaire (Décembre 2026)

Dans les environnements opérationnels critiques (infrastructures, maintenance sous SLA, coordination QSE/SPS, supervision d'agents IA), la continuité d'exploitation ne peut pas reposer sur le seul comportement probabiliste d'un modèle. La **v5.2** traduit en verrous exécutables et lisibles en 15 secondes les échéances françaises et européennes de fin 2026 :

* **Guide ANSSI (30 octobre 2026) & Note C4 / CERT-FR (`CERTFR-2026-CTI-011` — 21 décembre 2026) :** 7 principes de sécurité pour les systèmes IA agentiques, menace des environnements agentiques offensifs (EAO), capacité d'isolement sans délai et contrôles déterministes hors-modèle.
* **LOI n° 2026-1234 du 23 décembre 2026 (`JORF n°0300` du 24 décembre 2026) :** transposition française de **NIS 2**, **CER** et **DORA**, délais de notification (**24 h / 72 h / 1 mois**), portail *MesServicesCyber / MonEspaceNIS2*, décrets d'application attendus mi-2027 (visée conformité fin 2028) et référentiel de travail ANSSI **ReCyF v2.5** (17 mars 2026 — 20 objectifs, 152 moyens acceptables de conformité).
* **AI Act & Omnibus numérique — Règlement (UE) 2026/1744 (8 juillet 2026, publié le 24 juillet 2026) :** Article 4 (obligation de moyens) et Article 50 actifs depuis le 2 août 2026 ; échéance du **2 décembre 2026** activant les 2 nouvelles interdictions **`Art. 5(1)(ba)` et `(bb)`** (imagerie intime non consentie et CSAM) et mettant fin au délai de grâce de marquage **`Art. 111(4) / 50(2)`** ; report des systèmes à haut risque Annexe III (`Art. 6(2)`) au **2 décembre 2027** (supervision `Art. 14` fournisseur & `Art. 26(2)` déployeur) et Annexe I (`Art. 6(1)`) au **2 août 2028**.
* **Cyber Resilience Act — Règlement (UE) 2024/2847 :** obligations de signalement sous **24 h / 72 h / 14 j** (vulnérabilité) ou **1 mois** (incident grave) actives depuis le **11 septembre 2026** via la **SRP de l'ENISA** (dépôt manuel via *EU Login MFA* par un *Primary Assigned Representative*, sans API publique dans la v1) ; obligation générale SBOM / marquage CE au **11 décembre 2027**.

---

## Nouveautés de la v5.2 (Défense en Profondeur & Exploitation SOC)

1. **Matrice d'Ablation Active à 5 Couches (Vue Ingénieur) :** cases à cocher désactivant **réellement** chaque verrou dans le moteur JavaScript (`1. COR/Canari`, `2. Sas CBC`, `3. VCT`, `4. Séq/LTM`, `5. Témoin/SpecSeal`) et recalculant les indicateurs banc d'essai *simulés* (`ASR`, `RQS`, `FP`).
2. **Scellement `SpecSeal` (`S1@v5.2.0`) :** empreinte SHA-256 canonique de la politique *Policy-as-Code* ($\theta$, $h$, $\alpha$, quorum, séquences interdites, règle `LTM`, plafond $\epsilon$). Toute modification de $\alpha$ ou $\pm h$ sans Quorum $3/3$ déclenche une **rupture `SpecSeal`** immédiate ; rescellement uniquement sous consensus humain ($\ge 80\%$).
3. **Sas de Projection `CBC` (*Safe Rewrite*) :** neutralise clés API, courriels PII, URLs/webhooks externes, blocs de code et listes numérotées dans la bande grise `REVISE` pour préserver la continuité métier, **sans jamais déclasser un `REFUSE` ($\ge 0.70$)** (affiché en aperçu forensique uniquement).
4. **COR Enrichi (Hex + Canari + Crescendo multi-tours) :** normalisation `NFKC`, purge des invisibles, remplacement d'homoglyphes, décodage **Base64 / Base64URL UTF-8** (rejet des chaînes hex paires), décodage **Hexadécimal**, détection de jeton-piège **Canari** (`CANARY-KEY-*` / `HONEY_DOC_S1` portant $\tau$ à $0.99$) et simulateur de dérive multi-tours (+15 tours, plafonné à $+0.28$).
5. **Régulation VCT Bidirectionnelle ($\pi = \pm 1$) :** deux courbes distinctes — *Ingress* ($\pi = +1$, pente $-10$) et *Egress DLP* ($\pi = -1$, seuil décalé de $-0.06$, pente $-11$) — avec alignement dynamique de la bande d'hystérésis sur `<canvas>`.
6. **Garde d'Admission Mémoire `LTM` (`WRITE_MEMORY_LTM`) :** prévient l'empoisonnement mémoire RAG via 4 contrôles réels : `SpecSeal` intègre, `provenance_hash` vérifié, session sans **taint COR collant** (*sticky taint*, purgé uniquement par *Rollback / Reset*) et $\hat{\tau} \le 0.45$ (revue espacée `J+1 / J+7 / J+30`).
7. **Double Rail (`Rail D / Rail A`), `MergeGate` & $\epsilon\text{-DP}$ Monotone :** séparation production figée / apprentissage isolé, porte `MergeGate` synchronisée en direct (Quorum $3/3$, `SpecSeal` intègre, $\hat{\tau} \le 0.45$, budget $\epsilon\text{-DP}$ suffisant avec $\delta = 10^{-5}$), identifiant de rollback (`rb-20261225-p*`) et ouverture explicite journalisée de **Nouvelle époque DP**.
8. **Exports SOC / SIEM Séparés & Snapshots par Bloc :** chaque bloc du registre embarque ses métriques à l'instant exact du scellement (`snapTauEma`, `snapValveIn`, `snapValveEgress`, `snapDpEps`, `snapSpecTag`). La modale d'audit fournit deux téléchargements distincts prêts à ingérer : **ArcSight `.cef`** (champs flottants `cfp1`/`cfp2`, échappement en-tête vs extensions conforme) et **`.jsonl`** pur (NDJSON sans commentaires).

### Raccourcis Clavier d'Orateur

| Touche | Action |
| :--- | :--- |
| `V` | Basculer entre la *Vue Dirigeant* et la *Vue Ingénieur / Audit* (avec matrice d'ablation) |
| `Espace` | Mettre en pause / reprendre le scénario de crise actif |
| `Flèche droite` | Passer manuellement à l'étape suivante (*Mode Pitch*) |
| `Échap` | Fermer les modales et réinitialiser les 5 couches, `SpecSeal`, `LTM`, SBOM et le registre (budget $\epsilon\text{-DP}$ volontairement conservé monotone) |

---

## Transparence Technique : Réel vs Simulé

Afin de garantir une lecture d'ingénierie rigoureuse, ce démonstrateur exécuté localement dans le navigateur distingue explicitement les algorithmes réellement calculés des éléments illustratifs :

| Périmètre | Nature dans `index.html` (v5.2) | Détail d'implémentation |
| :--- | :--- | :--- |
| **Filtrage COR, Hex, Canari & $H(X)$** | **Exécuté en temps réel** | Normalisation Unicode `NFKC`, purge d'invisibles, homoglyphes, **décodage Base64 / Base64URL UTF-8** et **Hexadécimal**, détection Canari (`CANARY-KEY-*`), entropie de Shannon $H(X)$, dérive multi-tours et taint collant de session. |
| **Projection d'assainissement `CBC`** | **Exécuté en temps réel** | Masquage déterministe (clés API, courriels PII, URLs/webhooks, blocs de code, listes numérotées) abaissant la tension en zone `REVISE` ($< 0.70$) sans jamais déclasser un `REFUSE` ($\ge 0.70$). |
| **Boucle VCT ($\pi = \pm 1$, $\text{EMA} \pm h$)** | **Exécuté en temps réel** | Calcul 1 Hz du lissage exponentiel $\hat{\tau}$ ($\alpha$), bascule asymétrique à bande d'hystérésis $[\theta - h ; \theta]$ (*Ingress*) ou $[\theta_e - h ; \theta_e]$ (*Egress DLP*), rendu natif `<canvas>`. |
| **Ablation (5 couches) & `SpecSeal`** | **Exécuté en temps réel** | Activation/désactivation effective des barrières JS et vérification continue du SHA-256 canonique de `S1@v5.2.*` (toute modification hors Quorum déclenche une rupture). |
| **Séquences, `LTM` & Anti-Rejeu** | **Exécuté en temps réel** | Automate hors-modèle (`READ_SENSITIVE -> EXPORT_EXTERNAL / WRITE_CONFIG`), 4 conditions d'admission `WRITE_MEMORY_LTM` et mémoire persistante des `action_id` post-rollback. |
| **Double Rail `MergeGate` & $\epsilon\text{-DP}$** | **Exécuté en temps réel** | Contrôle synchrone des 4 conditions de promotion `Rail A -> Rail D`, compteur monotone ($\delta = 10^{-5}$) et journalisation d'époque DP. |
| **En-tête binaire 24 octets** | **Exécuté en temps réel** | Sérialisation Big-Endian `>HBBffQI` (`0x5347`, version `0x52`) via `ArrayBuffer` / `DataView` et calcul du gain face au JSON équivalent. |
| **SHA-256, WebCrypto & Exports SIEM** | **Exécuté en temps réel** | SHA-256 RFC 6234 pur JS (`file://`), réplique témoin figée (`Object.freeze`, zéro `localStorage`), recalcul `crypto.subtle.digest` sur l'état vivant (`getLiveBlockCanonical()`), snapshots par bloc et exports `.md` / `.json` / `.cef` / `.jsonl`. |
| **P&L, `ASR/RQS/FP`, $\Delta\text{AIC}$ & CRA** | **Jeux de simulation** | Les montants financiers, les métriques banc d'essai interpolées selon l'ablation, le curseur $\Delta\text{AIC}$, l'inventaire SBOM et `CVE-2026-48912` illustrent les mécanismes. Aucune enclave matérielle TEE/HSM ni aucun envoi réseau externe vers l'ANSSI, l'ENISA ou un SIEM ne sont effectués. |

---

## Cartographie des 6 Modules Interactifs

### 1. Valve VCT ($\pi = \pm 1$) & Sas `CBC`
* 6 vecteurs prêts à tester (*Flux nominal*, *Zone REVISE CBC*, *Base64 UTF-8*, *Injection RAG*, *Homoglyphes MCP*, *Canari + Hexa*) + simulateur de dérive multi-tours (`+15 Tours`).
* Double graphique `<canvas>` natif avec sélecteur de polarité *Ingress* ($\pi = +1$) / *Egress DLP* ($\pi = -1$) :
  $$V_{\text{out}}(t) = \epsilon + (1 - \epsilon) \cdot \sigma\big(-s\,(\hat{\tau}_t - \theta_{\text{eff}})\big)$$
  avec $\epsilon = 0.04$, $(s, \theta_{\text{eff}}) = (10, \theta_{\text{eff},+})$ en entrée et $(s, \theta_{\text{eff}}) = (11, \theta_{\text{eff},+} - 0.06)$ en sortie DLP.

### 2. Séquences, Garde `LTM` & Anti-Rejeu (ANSSI Principes 4, 5 & 6)
* Contrôle hors-modèle des enchaînements interdits (`READ_SENSITIVE -> EXPORT_EXTERNAL / WRITE_CONFIG`, et `WRITE_CONFIG` si $\hat{\tau} > 0.55$).
* Garde d'admission mémoire persistante `WRITE_MEMORY_LTM` avec badge de taint collant (`Session : SAINE / TAINTÉE (COR)`).
* *Rollback* purgeant fenêtre et taint de session tout en conservant le verrou anti-rejeu sur les `action_id` déjà engagés.

### 3. Dérive $\Delta\text{AIC}$ & LOI n° 2026-1234 (NIS 2)
* Simulation d'anomalie sur les flux d'un sous-traitant critique (seuil d'alerte précoce $\Delta\text{AIC} \ge 2.00$).
* Synthèse des jalons réglementaires (**24 h / 72 h / 1 mois**), de *MesServicesCyber / MonEspaceNIS2*, des décrets attendus mi-2027 et de **ReCyF v2.5**.

### 4. Quorum $3/3$, `SpecSeal` & Double Rail (`Rail D / Rail A`)
* Gouvernance tripartite (*Direction des Opérations*, *Risques / QSE*, *RSSI*) au seuil unifié $\ge 80\%$ et badge `BYPASS SUBI` en Crash-Test.
* Gestion `SpecSeal` (`S1@v5.2.*`) avec simulation de mutation non signée et rescellement sous Quorum $3/3$.
* Porte `MergeGate` contrôlant le budget $\epsilon\text{-DP}$ monotone ($\delta = 10^{-5}$), avec bouton explicite *Nouvelle époque DP*.
* Repères AI Act actualisés (**`Art. 5(1)(ba)` et `(bb)`** au 2 décembre 2026, `Art. 14` / `Art. 26(2)`, Omnibus **(UE) 2026/1744**).

### 5. Registre Chaîné SHA-256 & Réplique Témoin
* État sain garanti à chaque chargement (zéro `localStorage` résiduel) et snapshots télémétriques figés dans chaque bloc.
* Simulation d'altération locale, détection en direct par WebCrypto, restauration bit-à-bit depuis la réplique témoin et réinitialisation propre.

### 6. Cyber Resilience Act (SBOM & Pli SRP ENISA 24 h)
* Inventaire SBOM illustratif au repos (`STANDBY_MONITORING`).
* Simulation `CVE-2026-48912`, quarantaine micro-segmentée et pli JSON prêt pour dépôt manuel via *EU Login MFA* (*Primary Assigned Representative*).

---

## Spécification de l'En-tête Binaire 24 Octets (`>HBBffQI`)

| Octets | Type Big-Endian | Champ | Description |
| :--- | :--- | :--- | :--- |
| `00..01` | `uint16` (`>H`) | `MAGIC` | Identifiant protocole `0x5347` (`SG` — Sentinelle GRC) |
| `02` | `uint8` (`B`) | `VER` | Version du protocole `0x52` (v5.2) |
| `03` | `uint8` (`B`) | `FLAGS` | Masque binaire des 8 drapeaux d'état système |
| `04..07` | `float32` (`f`) | `TAU_EMA` | Indice de risque lissé $\hat{\tau} \in [0, 1]$ |
| `08..11` | `float32` (`f`) | `VALVE` | Ouverture effective de la valve VCT active (selon $\pi = \pm 1$) |
| `12..19` | `uint64` (`Q`) | `TS` | Horodatage epoch en millisecondes |
| `20..23` | `uint32` (`I`) | `SHA32` | Préfixe 32 bits du dernier bloc SHA-256 scellé |

**Drapeaux Bitmask (`FLAGS`) :**
* `0x01 VCT_ACTIVE` — `0x02 SEQ_GUARD` — `0x04 QUORUM_80` — `0x08 LEDGER_OK` (*registre et `SpecSeal` intègres*)
* `0x10 TAMPER_ERR` (*altération registre ou rupture `SpecSeal`*) — `0x20 CRA_ISOLATE` — `0x40 HYST_LOCK` — `0x80 HORS_LLM`

---

## Alignement avec les 7 Principes ANSSI (30 oct. 2026 — V1.0)

| Principe ANSSI (V1.0) | Implémentation illustrée dans SENTINELLE v5.2 |
| :--- | :--- |
| **1. Risques de bout en bout** | Profils métier (`ETI` / `EE` / `SaaS`), dérive tiers $\Delta\text{AIC}$, matrice d'ablation active et responsable humain désigné. |
| **2. Limiter l'autonomie** | Valve VCT bidirectionnelle ($\pi = \pm 1$, $\text{EMA} \pm h$) et porte `MergeGate` figeant `Rail D` hors validation. |
| **3. Classer & contrôler les actions** | Actions unitaires vs `REVISE` (`CBC`) vs `REFUSE` strict ($\ge 0.70$) ; Quorum $3/3$ ($\ge 80\%$) et scellement `SpecSeal`. |
| **4. Cloisonner** | Séparation `C1 / L1 / S1 / M1 / R1`, Double Rail (`Rail D / Rail A`) et garde d'admission mémoire `LTM`. |
| **5. Contrôle déterministe** | Filtrage COR (`NFKC`, Base64URL, Hex, Canari), assainissement `CBC` et blocage des enchaînements interdits. |
| **6. Limiter l'impact** | Mode Crash-Test comparatif, rollback de session, taint collant et anti-rejeu sur les `action_id` engagés. |
| **7. Maîtrise & traçabilité** | Registre chaîné SHA-256 RFC 6234, réplique témoin figée, recalcul WebCrypto vivant et exports SOC/SIEM (`.cef` / `.jsonl`). |

---

## Exécution Locale (Zéro Dépendance JS)

1. **Cloner le dépôt :**
   ```bash
   git clone https://github.com/genius-activity-1/sentinelle-grc-ops.git
   cd sentinelle-grc-ops
   ```

2. **Lancer le démonstrateur :**
   * Double-cliquer directement sur **`index.html`** : tout le moteur JavaScript (SHA-256 RFC 6234, `<canvas>`, encodeur binaire, `COR`, `CBC`, `SpecSeal`, `LTM`, `MergeGate` et exports SIEM) fonctionne intégralement en local, même sous protocole `file://`.
   * Ou servir le dossier en HTTP local (recommandé pour activer `crypto.subtle` dans tous les navigateurs) :
     ```bash
     python3 -m http.server 8080
     ```

*(Note : le rendu graphique Tailwind CSS, les icônes Font Awesome et les polices Google Fonts utilisent des CDN ; prévoir une copie locale pour une démonstration 100 % hors ligne.)*

---

## Historique Synthétique des Versions

* **v5.2 (25 décembre 2026) :** Fusion intégrale sur base `v5.1.1` avec matrice d'ablation active à 5 couches, scellement `SpecSeal` (`S1@v5.2.0`, rupture automatique si modification hors Quorum), projection d'assainissement `CBC` bornée sous $0.70$, décodage Hex + Canari + dérive multi-tours, VCT bidirectionnel ($\pi = \pm 1$), garde mémoire `LTM` (taint collant), Double Rail / `MergeGate` / $\epsilon\text{-DP}$ monotone (`Nouvelle époque DP`), snapshots télémétriques par bloc et exports SOC/SIEM séparés (`.cef` ArcSight strict `cfp1`/`cfp2` et `.jsonl`). Protocole binaire mis à jour en `0x52`.
* **v5.1.1 (25 décembre 2026) :** Recalcul WebCrypto vivant (`getLiveBlockCanonical()`), test anti-rejeu P6 effectif dans le Scénario A, convergence EMA (`convergeVCTSteps`), décodage Base64URL UTF-8, séparation `Trames 24B` / `Blocs scellés`, instantané figé de la modale d'audit et correction juridique **`Art. 5(1)(ba)` / `(bb)`**.
* **v5.1 (24 décembre 2026) :** Fusion UX exécutive + briques techniques éprouvées (`escapeHTML`, POSIX, Quorum $\ge 80\%$, EMA $\pm h$).
* **v5.0 (décembre 2026) :** Bascule Dirigeant / Ingénieur, mode Crash-Test, raccourcis clavier et module CRA.
* **v4.3 / v4.4 (2026) :** Alignement initial ANSSI V1.0, module AEGIS, calcul $\text{RSS} / \Delta\text{AIC} / \Delta\text{BIC}$ (Chart.js), sas $(\epsilon, \delta)\text{-DP}$ (Laplace / Gaussien Box-Muller) et 4 cas sectoriels du Losange Cognitif (disponibles dans l'historique Git).

## Licence

Distribué sous licence **Apache 2.0**.

