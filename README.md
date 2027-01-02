# SENTINELLE GRC & OPS — v7.0.0 (Module 8 Topologie SPOF & CAPEX, Air-Gapped, RFC 6962 & Recette 12/12)

> **Spécification exécutable & vitrine interactive 100 % autonome (zéro CDN externe, CSP stricte `default-src 'none'`) de gouvernance déterministe pour agents IA et flux critiques.**
>
> **Note d'architecture & portabilité Rust :** Ce fichier HTML unique est conçu comme un **banc d'essai visuel et exécutable** permettant à un COMEX, un RSSI ou un architecte de manipuler le concept en direct sans aucune installation. Il ne vise pas à remplacer un proxy de production en JavaScript : l'ensemble des briques algorithmiques sous-jacentes (trame binaire fixe 32 octets Big-Endian + `CRC-16`, valve continue `VCT` à lissage EMA et hystérésis $\pm h$, détection exacte des SPOF par **Tarjan**, connectivité algébrique **Fiedler $\lambda_2$** par Jacobi, détecteurs **CUSUM $S^+$** et $\Delta\text{AICc}$, optimisation budgétaire **Sac à dos 0/1 CAPEX**, chaîne `SHA-256`, Arbre de Merkle **RFC 6962-style** et multisignature `ECDSA P-256`) sont purement déterministes, sans dépendance lourde et pensées pour être **portées directement dans un noyau ou un proxy Rust**.

* **Démo Live Interactive :** <https://genius-activity-1.github.io/sentinelle-grc-ops/>
* **Dépôt GitHub :** `https://github.com/genius-activity-1/sentinelle-grc-ops`
* **Architecture de référence :** *Losange Cognitif* (`ARCH-LOSANGE-V4.2` — Pôles `C1 / L1 / S1 / M1 / R1` + Couche Topologique `T1`)
* **Auteur :** Richard Morin (Direction des Opérations, Projets Critiques & QSE) — **Licence Apache 2.0**

---

## Vue d'ensemble des 8 Modules Intégrés

Le démonstrateur réunit en un seul fichier autonome :
* **Contrôle hors-modèle & Red-Team :** banc Red-Team réel (36+ vecteurs, ablation VCT / COR / CBC / Séq mesurable), `COR` durci (`\p{Cf}`, anti-Zalgo, double passe Base64/Hex), Sas `CBC`, valve `VCT` bidirectionnelle ($\pi = \pm 1$, $\text{EMA} \pm h$).
* **Sécurité MCP & Anti-EAO :** pare-feu `MCP` JSON-RPC 2.0 (jeton hors-LLM anti-*Confused Deputy*, garde **Anti-EAO** `CERTFR-2026-CTI-011`, anti-rejeu P6), *Kill-Switch* ciblé écriture seule (ERP maintenu en lecture seule).
* **Module 8 Topologie & Résilience :** carte de contagion 60 FPS sur 14 actifs, SPOF exacts **Tarjan** vitaux vs périphériques, connectivité algébrique **Fiedler $\lambda_2$** par Jacobi, détecteur **CUSUM $S^+$** et optimiseur budgétaire **Sac à dos 0/1 CAPEX** idempotent indexé COMEX & soumis au Quorum 3/3.
* **Gouvernance, Cryptographie & Audit :** Multisig WebCrypto `ECDSA P-256` (3/3) *fail-closed* anti-downgrade strict (`crypto_mode` scellé), `SpecSeal` en JSON canonique trié, Arbre de Merkle **RFC 6962-style** (`LEAF:`/`NODE:`, anti-CVE-2012-2459) + export `proof.json`, trame binaire **32 octets (`0x60`, `CRC-16` inclus)**, bruit $(\varepsilon, \delta)\text{-DP}$ CSPRNG (`Laplace` / `Box-Muller`).
* **Conformité & Crise :** profil Banque / Assurance **DORA** & matrice **Multi-Guichets** (ANSSI / ACPR / ENISA / CNIL), 5 scénarios de crise couplés (dont Facture PDF piégée), statistiques réelles $\text{RSS} / \Delta\text{AIC} / \Delta\text{AICc} / \Delta\text{BIC}$ ($n \ge 8$), export `CycloneDX v1.7` VEX strict, recette **12/12**, synthèse PDF COMEX (`@media print`) et vérificateur Python autonome `verify_sentinelle_audit.py`.

---

## Architecture — Losange Cognitif, Pipeline Hors-Modèle & Topologie (v7.0.0)

```mermaid
flowchart TB
    subgraph INPUT["Entree & Surface d'Attaque"]
        U["Utilisateur / RAG PDF / API Tiers"]
        TOKEN["Jeton Verifie Hors-LLM (mTLS / OIDC)"]
    end

    subgraph DIAMOND["LOSANGE COGNITIF — 100% AIR-GAPPED (ZERO CDN / CSP STRICTE)"]
        C1["C1 — COR Durci\nNFKC • \\p{Cf} • Zalgo • Homoglyphes • 2x B64/Hex • Canari"]
        CBC["Sas de Projection CBC\nMasquage PII/Secrets • Garde hasCritical"]
        VCT["L1 — Valve VCT Bidirectionnelle\nIngress (+1) / Egress DLP (-1) • EMA +/- h"]
        S1["S1 — SpecSeal Trie & Multisig ECDSA 3/3\ncrypto_mode & topologie scelles • Anti-Downgrade"]
        M1["M1 — Pare-Feu MCP, Garde Anti-EAO & P5/P6\nAnti-Spoof • <= 5/10s • 07h-20h UTC • FR/EU • LTM"]
        T1["T1 — Module 8 : Topologie, SPOF & CAPEX\nCarte 60 FPS • Tarjan Vital • Fiedler Jacobi • CUSUM • Knapsack 0/1"]
        R1["R1 — Registre SHA-256, Merkle RFC 6962 & 32B\nSnapshots Scelles • LEAF:/NODE: • DP CSPRNG"]
    end

    subgraph OUT["Execution Protegee, Kill-Switch & Conformite"]
        KS["Kill-Switch Cible (4 Connecteurs)\nLecture Seule ERP Maintenue (RO OK)"]
        MG["Matrice Multi-Guichets\nANSSI 24h • ACPR/DORA 4h • ENISA 24h • CNIL 72h"]
        AUDIT["Exports Audit & SIEM\nCEF • JSONL • CycloneDX 1.7 • PDF COMEX • verify.py"]
    end

    U --> C1 --> CBC --> VCT
    VCT --> M1
    TOKEN --> M1
    S1 -. "Scellement politique & seuils" .-> VCT
    S1 -. "Scellement regles Anti-EAO & budget" .-> M1
    S1 -. "Quorum 3/3 sur CAPEX & parametres" .-> T1
    M1 --> KS
    KS <--> T1
    VCT --> R1
    M1 --> R1
    S1 --> R1
    T1 --> R1
    R1 --> MG
    T1 -. "Blast Radius / PII / CUSUM" .-> MG
    R1 --> AUDIT
```

---

## Contexte & Actualité Réglementaire (Décembre 2026)

La **v7.0.0** traduit en verrous déterministes et en cartographie de résilience topologique exécutables localement les cadres réglementaires français et européens en vigueur fin 2026 :

* **Guide ANSSI V1.0 (30 octobre 2026) & Note C4 / CERT-FR (`CERTFR-2026-CTI-011` — 21 décembre 2026) :** 7 principes de sécurité pour les systèmes IA agentiques, menace des environnements agentiques offensifs (EAO), contre-mesures de **limitation de cadence**, **heures ouvrées**, **géofencing**, contrôles déterministes hors-modèle, cloisonnement topologique (*Blast Radius*) et isolement sans délai (*Kill-Switch*).
* **LOI n° 2026-1234 du 23 décembre 2026 (`JORF n°0300` du 24 décembre 2026) :**
  * **Titre II — NIS 2 (Art. 17) & CER :** délais **24 h / 72 h / 1 mois**, portail *MesServicesCyber / MonEspaceNIS2*, décrets d'application attendus mi-2027 (visée conformité fin 2028) et référentiel ANSSI **ReCyF v2.5** (17 mars 2026 — 20 objectifs, 152 MAC).
  * **Titre III — DORA (Art. 47–69) :** entités financières régulées (Banque / Assurance), notification initiale **ACPR** sous **4 h après classification (max 24 h)**, intermédiaire 72 h et rapport final 1 mois.
* **AI Act & Omnibus numérique — Règlement (UE) 2026/1744 (8 juillet 2026, publié le 24 juillet 2026) :** Articles 4 et 50 actifs depuis le 2 août 2026 ; échéance du **2 décembre 2026** activant **`Art. 5(1)(ba)` et `(bb)`** (imagerie intime non consentie / CSAM) et mettant fin à la période transitoire de marquage **`Art. 111(4) / 50(2)`** ; report Annexe III (`Art. 6(2)`) au **2 décembre 2027** (`Art. 14` fournisseur & `Art. 26(2)` déployeur) et Annexe I (`Art. 6(1)`) au **2 août 2028**.
* **Cyber Resilience Act — Règlement (UE) 2024/2847 :** signalement actif depuis le **11 septembre 2026** via la **SRP de l'ENISA** (*EU Login MFA*, *Primary Assigned Representative*, sans API publique v1) — **24 h / 72 h / 14 j après correctif (`AEV`, Art. 3(42))** ou **1 mois après notification 72 h (`SI`, Art. 3(44))** ; obligation générale SBOM / marquage CE au **11 décembre 2027**.
* **RGPD (Art. 33) :** qualification **CNIL (72 h)** synchronisée en direct dès détection de données personnelles (PII) par le sas `CBC` ou exposition du nœud `Base RH & PII` sur la carte topologique.

---

## Nouveautés Majeures de la v7.0.0 (Module 8 : Topologie, SPOF & Arbitrage CAPEX)

1. **8e Onglet Unifié (`8. Topologie, SPOF & CAPEX`) & Partage d'État Strict :**
   * Carte Canvas 60 FPS modélisant 14 actifs (tiers externes, sas d'ingestion/sortie, agents IA, passerelles MCP et 4 actifs vitaux `CORE_ERP`), avec arrêt automatique du `requestAnimationFrame` hors onglet actif et suspension en arrière-plan (`document.hidden`).
   * Synchronisation 1-pour-1 avec l'onglet 3 (`state.killSwitches`) : la coupure de `mcp-erp-connector` bloque les flux d'écriture tout en préservant l'affichage `RO ONLY` (lecture seule ERP maintenue à $100\ \%$), et le déclenchement automatique MCP (`TOPO_AUTO_KS`) s'exécute directement dans la boucle dynamique dès franchissement du seuil VCT.
   * Adaptation **Vue Dirigeant / Vue Ingénieur** des 5 KPIs topologiques (*Périmètre d'Impact Actif*, *Tendance de Propagation*, *Points de Défaillance Uniques*, *Indice de Maillage*, *Alerte Dérive Cumulée*).
2. **Algorithmes Structurels Exacts & Optimisation CAPEX Gouvernée par Quorum 3/3 :**
   * **Tarjan exact** distinguant visuellement les **SPOF critiques vitaux** (dont la perte fragmente directement la composante `CORE_ERP`, ex. `core_pii` $\leftrightarrow$ `core_wh`) des **SPOF périphériques**.
   * **Connectivité algébrique Fiedler $\lambda_2$** calculée par rotations de Jacobi avec convergence renforcée ($\max(600, 10n^2)$ itérations), pour le graphe global et le sous-graphe vital.
   * **Programmation dynamique Sac à dos 0/1** sur 10 mesures de résilience (`M1` à `M10`, incluant `M8` bac à sable LTM et `M9` passerelle Egress DLP) dont les gains annuels s'indexent dynamiquement sur le profil financier COMEX de l'onglet 4.
   * Le déploiement CAPEX est **idempotent** (`appliedCapexIds`), exige le **Quorum ECDSA 3/3** et un `SpecSeal` sain, et scelle la section `topology` (`frc_alpha`, `miasma_diff`, `applied_capex`) dans le JSON canonique trié de `S1`.
3. **Couplage Bout-en-Bout des 5 Scénarios de Crise (A–E), Multi-Guichets & Parité CLI :**
   * Chaque scénario (`A` EAO, `B` Sous-Traitant, `C` Auto-modification, `D` CRA, `E` Facture PDF piégée) injecte son onde de choc sur la topologie et alimente en temps réel la matrice **Multi-Guichets** (ANSSI / ACPR / ENISA / CNIL 72 h), la matrice **ReCyF v2.5** et la fiche **PDF COMEX**.
   * Conservation bit-à-bit du format canonique SHA-256 (`buildCanonicalBlockString`), de l'arbre de Merkle `RFC6962-DOMAIN-PROMOTE` et de la trame binaire **32 octets (`0x60`)** : les exports `.jsonl` enrichis des métriques topologiques restent $100\ \%$ compatibles avec `verify_sentinelle_audit.py`.
   * Extension de la **recette déterministe de 8/8 à 12/12 assertions** (ajout de Tarjan haltère, Jacobi $\lambda_2$ déconnecté/$C_4$, confinement $F_{ij}=0$ + idempotence `SpecSeal` CAPEX, et optimalité Knapsack 0/1 face au glouton), validées automatiquement en CI Node.js + Python.

---

## Transparence Technique : Réel vs Simulé (v7.0.0)

| Périmètre | Nature | Détail d'implémentation |
| :--- | :--- | :--- |
| **CSS / CSP / *Air-Gapped*** | **Exécuté en temps réel** | Zéro requête réseau externe, zéro CDN, `connect-src 'none'`, fonctionnement hors ligne garanti. |
| **COR durci, Canari & CBC** | **Exécuté en temps réel** | `NFKC`, `/\p{Cf}/gu`, anti-Zalgo `/\p{M}{3,}/gu`, homoglyphes étendus, double passe B64/B64URL (filtre imprimable $\ge 85\ \%$) & Hex, Sas CBC actif même sous $0.45$, garde `hasCritical` sans remise sur motifs critiques ni `REFUSE` ($\ge 0.70$). |
| **Banc Red-Team (36+ vecteurs)** | **Exécuté en temps réel** | Calcul effectif de `ASR / RQS / FP` selon les 5 cases d'ablation (`RT-33 / RT-34` pour VCT, `RT-35` `\u00AD`+bidi, `RT-36` double B64) et ajout de vecteurs `custom`. |
| **VCT ($\pi = \pm 1$), `MCP` Anti-EAO & `LTM`** | **Exécuté en temps réel** | Lissage EMA, bande d'hystérésis $\pm h$, jeton `mTLS/OIDC` hors-LLM, `COR` durci sur arguments JSON-RPC, garde Anti-EAO ($\le 5/10\ \text{s}$, $07\text{h}\text{--}20\text{h}\ \text{UTC}$, `FR/EU`), anti-rejeu P6, 4 *Kill-Switch* câblés (`erp` écriture seule), taint collant LTM. |
| **Module 8 : Graphe, Tarjan, Fiedler $\lambda_2$, CUSUM & Knapsack 0/1** | **Exécuté en temps réel** | Détection exacte des points d'articulation (vitaux vs périphériques) et ponts par Tarjan, valeur propre de Fiedler $\lambda_2$ par Jacobi ($\max(600, 10n^2)$), détecteur cumulatif $S^+$, sac à dos 0/1 exact idempotent scellé dans `SpecSeal`. |
| **$\text{RSS} / \Delta\text{AIC} / \Delta\text{AICc} / \Delta\text{BIC}$, Multi-Guichets & $(\varepsilon, \delta)\text{-DP}$** | **Exécuté en temps réel** | Rupture de régime sur série éditable ($n \ge 8$), calcul dynamique ANSSI / ACPR / ENISA / CNIL couplé à la topologie, tirage CSPRNG `Laplace` et `Box-Muller`. |
| **SHA-256, Merkle RFC 6962, `ECDSA P-256`, 32B & Recette 12/12** | **Exécuté en temps réel** | Snapshots scellés dans le SHA-256 RFC 6234, vérification témoin à l'import, Merkle `LEAF:/NODE:` + promotion impairs + `proof.json`, WebCrypto *fail-closed* anti-downgrade strict, trame 32B `CRC-16` inclus, 12 assertions de recette. |
| **Exports SIEM, `CycloneDX v1.7`, PDF & CLI** | **Exécuté en temps réel** | `.cef` exhaustif (`rt` epoch ms), `.jsonl` pur enrichi Module 8, `.cdx.json` strict VEX (`not_affected` + `protected_at_runtime`), fiche `@media print` COMEX, `verify_sentinelle_audit.py`. |
| **Propagation Topologique $V(t)$, Finances, `SIM-CRA-2026-001`, Origine EAO & Réseau** | **Simulé / Illustratif** | Dynamique topologique synthétique de propagation sur 14 actifs (indicateur composite $V(t)$ et $\Delta V_{16}$), hypothèses monétaires et gains CAPEX indexés éditables, actif SBOM/CBOM synthétique sans collision CVE publique, sélecteur simulé de zone IP/horaire UTC pour le banc Anti-EAO, aucune enclave TEE/HSM ni envoi réseau externe. |

---

## Spécification de l'En-tête Binaire 32 Octets (`>HBBbBHfffIIHH`, CRC-16 inclus)

| Octets | Type Big-Endian | Champ | Description |
| :--- | :--- | :--- | :--- |
| `00..01` | `uint16` (`>H`) | `MAGIC` | Identifiant protocole `0x5347` (`SG`) |
| `02` | `uint8` (`B`) | `VER` | Version protocole filaire `0x60` (rétro-compatible v6.x / v7.0) |
| `03` | `uint8` (`B`) | `FLAGS` | Masque 8 bits (`VCT`, `SEQ/EAO`, `QUORUM`, `LEDGER_OK`, `TAMPER`, `ISOLATE`, `HYST`, `HORS_LLM`) |
| `04` | `int8` (`b`) | `POLARITY` | Polarité active ($+1$ Ingress / $-1$ Egress DLP) |
| `05` | `uint8` (`B`) | `SPEC_PATCH` | Numéro de révision patch `SpecSeal` |
| `06..07` | `uint16` (`H`) | `BLOCK_IDX` | Indice du dernier bloc scellé |
| `08..19` | $3 \times \text{float32}$ (`fff`) | `TAU_EMA / V_IN / V_EG` | Tension lissée $\hat{\tau}$ et ouvertures des deux valves |
| `20..23` | `uint32` (`I`) | `TS_SEC` | Horodatage epoch en secondes |
| `24..27` | `uint32` (`I`) | `SHA32` | Préfixe 32 bits du dernier bloc SHA-256 |
| `28..29` | `uint16` (`H`) | `DP_EPS_X100` | Budget $\varepsilon\text{-DP}$ consommé ($\times 100$) |
| `30..31` | `uint16` (`H`) | `CRC16` | `CRC-16/CCITT-FALSE` calculé sur les octets `00..29` |

---

## Raccourcis Clavier d'Orateur

| Touche | Action |
| :--- | :--- |
| `V` | Basculer entre la *Vue Dirigeant* et la *Vue Ingénieur / Audit* |
| `Espace` | Mettre en pause / reprendre le scénario de crise actif |
| `Flèche droite` | Avancer manuellement à l'étape suivante (*Mode Pitch*) |
| `Tab` / `Shift+Tab` | Navigation clavier confinée (piège à focus) à l'intérieur des modales actives |
| `Échap` | Fermer une modale ouverte, ou (hors modale) réinitialiser complètement les 5 couches, la topologie Module 8 (14 actifs et CAPEX), la garde Anti-EAO, le Multisig `3/3`, le registre Genesis, `SpecSeal`, LTM, MCP, Kill-Switch et SBOM (budget $\varepsilon\text{-DP}$ conservé monotone) |

---

## Exécution Locale, Contre-Vérification CLI & CI GitHub Actions

Pour activer **WebCrypto natif** (`SHA-256` natif, signatures **`ECDSA P-256`** réelles et contrôle anti-downgrade actif), servir le dossier localement en HTTP :

```bash
git clone https://github.com/genius-activity-1/sentinelle-grc-ops.git
cd sentinelle-grc-ops
python3 -m http.server 8080
```

Vérifier hors navigateur un export `.jsonl`, une trame binaire 32 octets, une preuve d'inclusion Merkle `RFC6962-DOMAIN-PROMOTE` et un bundle `specseal_policy.json` (Python 3.8+, zéro dépendance externe) :

```bash
python3 verify_sentinelle_audit.py sentinelle_v7_0_0_2026-12-29.jsonl \
  "5347 608F ..." \
  --merkle-proof merkle_proof_bloc_2_v7_0_0.json \
  --policy specseal_policy_S1@v7.0.0.json
```

Le workflow **`.github/workflows/ci.yml`** exécute automatiquement à chaque `push` / `pull_request` :
1. Les contrôles *Air-Gapped* (absence totale de CDN et de `<script src=`, présence de la CSP `default-src 'none'` / `connect-src 'none'`, présence des composants Module 8, absence de `Math.random()` dans DP) et `node --check`.
2. L'exécution réelle du moteur JavaScript dans un sandbox Node.js (WebCrypto natif) : validation de la **recette 12/12**, du **corpus Red-Team 36 vecteurs** (`ASR = 0 %`, `FP = 0 %`, `RQS = 5.0/5`), de l'impact mesurable des profils d'ablation (`no_cor`, `no_cbc`, `no_vct`, `no_seq`, agent nu), et des invariants structurels du **Module 8** (détection SPOF vital `core_pii`, levée par redondance `M1` avec hausse de $\lambda_{2,\text{vital}}$, et optimalité Knapsack CAPEX).
3. Le contrôle de **parité bit-à-bit JS $\leftrightarrow$ Python** (JSON canonique trié `SpecSeal` incluant la section `topology`, racine Merkle `RFC6962-DOMAIN-PROMOTE`, chaîne canonique de bloc).
4. L'extraction de `verify_sentinelle_audit.py` suivie d'un test positif complet (sur un `.jsonl` v7.0.0 enrichi des champs topologiques) et de **10 tests négatifs / garde-fous** (altération snapshot, `tampered: true`, `idx` non séquentiel, `CRC-16` corrompu, `SpecSeal` VCT altéré, `SpecSeal` topologie altéré, *downgrade* `crypto_mode` incohérent, preuve Merkle falsifiée, schéma Merkle legacy/absent, avertissement explicite `ECDSA` et `fallback-sha256-sim`).

---

## Historique Synthétique des Versions

* **v7.0.0 (29 décembre 2026) :** Fusion complète du **Module 8 (Topologie, Contagion, SPOF Tarjan & Arbitrage CAPEX 0/1)** dans l'interface unifiée (`tab-topo`), partage d'état strict (`state.topo`, `state.killSwitches`, `state.layers`), distinction **SPOF vitaux (`CORE_ERP`) vs périphériques**, convergence **Jacobi $\lambda_2$** renforcée, déploiement CAPEX **idempotent** (`M1`–`M10` complets dont `M8`/`M9`) indexé sur le modèle financier COMEX et soumis au **Quorum ECDSA 3/3 + `SpecSeal`**, couplage des 5 scénarios A–E avec la matrice **Multi-Guichets**, **ReCyF v2.5** et la fiche **PDF COMEX**, conservation bit-à-bit du schéma `verify_sentinelle_audit.py` / trame `0x60`, **recette portée à 12/12** et **CI GitHub Actions v7.0.0**.
* **v6.1.1 (26 décembre 2026) :** Suppression totale du CDN Tailwind + feuille CSS autonome + **CSP stricte** (100 % *air-gapped*), anti-downgrade Multisig strict (`crypto_mode` scellé dans `spec_policy` + rejet `SIM:` en contexte WebCrypto), **`SpecSeal` JSON canonique trié**, **`COR` durci** (`/\p{Cf}/gu`, anti-Zalgo, homoglyphes étendus, double passe B64/Hex), corpus Red-Team porté à **36 vecteurs** (`RT-35`, `RT-36`), **Merkle RFC 6962-style** (`LEAF:`/`NODE:` + promotion impairs anti-CVE-2012-2459), **CSPRNG** pour $(\varepsilon, \delta)\text{-DP}$, $\Delta\text{AICc}$ à $n \ge 8$, en-tête `sticky` allégé, **recette 8/8** et **CI Node.js + Python avec tests de parité croisée**.
* **v6.1.0 (26 décembre 2026) :** Garde **Anti-EAO** (`CERTFR-2026-CTI-011`) scellée dans `SpecSeal`, profil **Banque / Assurance DORA** (Titre III Loi 2026-1234) + matrice **Multi-Guichets** (ANSSI / ACPR / ENISA / CNIL), **Scénario de crise E** (*Facture PDF piégée*), recette 7/7, diagramme Mermaid et CI initiale.
* **v6.0.3 (26 décembre 2026) :** Unification des branches v6.0.2, pare-feu `MCP` durci (jeton hors-LLM anti-*Confused Deputy*, `COR` sur arguments, anti-rejeu P6), vérification cryptographique de `witnessReplica` à l'import, conformité VEX stricte `CycloneDX v1.7`, `verify_sentinelle_audit.py` étendu et fiche **PDF COMEX**.
* **v6.0.2 / v6.0.1 / v6.0 (26 décembre 2026) :** Refonte claire institutionnelle, banc Red-Team live (34 vecteurs), Multisig `ECDSA P-256`, `SpecSeal`, pare-feu `MCP`, Arbre de Merkle, protocole **32B (`0x60`) + `CRC-16`**, CRA (`AEV` / `SI`) + `SIM-CRA-2026-001`, Duel *Split-Screen* et `verify_sentinelle_audit.py`.
* **v5.2 / v5.1 / v5.0 (décembre 2026) :** Ablation 5 couches, Sas `CBC`, VCT bidirectionnel, garde `LTM`, Double Rail $\varepsilon\text{-DP}$, anti-rejeu P6, bascule Dirigeant/Ingénieur, mode Crash-Test et module CRA.

---

## Licence

Distribué sous licence **Apache 2.0** (voir le fichier `LICENSE`). Les contributions, réutilisations et portages (notamment vers un noyau ou proxy **Rust**) sont autorisés dans le respect des clauses d'attribution, de traçabilité des modifications et de protection du nom/de la marque prévues par la licence Apache 2.0.