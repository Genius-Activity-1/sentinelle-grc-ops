# SENTINELLE GRC & OPS — v6.1.1 (Durci, Zéro CDN Air-Gapped, RFC 6962 & Recette 8/8)

> **Démonstrateur interactif 100 % autonome (zéro CDN externe, CSP stricte `default-src 'none'`) de gouvernance déterministe pour agents IA et flux critiques : banc Red-Team réel (36+ vecteurs, ablation VCT / COR / CBC / Séq mesurable), Multisig WebCrypto `ECDSA P-256` (3/3) *fail-closed* anti-downgrade strict (`crypto_mode` scellé), `SpecSeal` en JSON canonique trié, `COR` durci (`\p{Cf}`, anti-Zalgo, double passe Base64/Hex), Sas `CBC`, VCT bidirectionnel ($\pi = \pm 1$, $\text{EMA} \pm h$), pare-feu `MCP` JSON-RPC 2.0 (jeton hors-LLM anti-*Confused Deputy*, garde **Anti-EAO** `CERTFR-2026-CTI-011`, anti-rejeu P6), *Kill-Switch* ciblé écriture seule, profil Banque / Assurance **DORA** & matrice **Multi-Guichets** (ANSSI / ACPR / ENISA / CNIL), 5 scénarios de crise (dont Facture PDF piégée), statistiques réelles $\text{RSS} / \Delta\text{AIC} / \Delta\text{AICc} / \Delta\text{BIC}$ ($n \ge 8$), bruit $(\varepsilon, \delta)\text{-DP}$ CSPRNG (`Laplace` / `Box-Muller`), Arbre de Merkle **RFC 6962-style** (`LEAF:`/`NODE:`, anti-CVE-2012-2459) + export `proof.json`, trame binaire **32 octets (`0x60`, `CRC-16` inclus)**, export `CycloneDX v1.7` VEX strict, recette **8/8**, synthèse PDF COMEX (`@media print`) et vérificateur Python autonome `verify_sentinelle_audit.py`.**

* **Démo Live Interactive :** <https://genius-activity-1.github.io/sentinelle-grc-ops/>
* **Dépôt GitHub :** `https://github.com/genius-activity-1/sentinelle-grc-ops`
* **Architecture de référence :** *Losange Cognitif* (`ARCH-LOSANGE-V4.2` — Pôles `C1 / L1 / S1 / M1 / R1`)
* **Auteur :** Richard Morin — Licence Apache 2.0

---

## Architecture — Losange Cognitif & Pipeline Déterministe Hors-Modèle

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
        S1["S1 — SpecSeal Trie & Multisig ECDSA 3/3\ncrypto_mode scelle • Anti-Downgrade Strict"]
        M1["M1 — Pare-Feu MCP, Garde Anti-EAO & P5/P6\nAnti-Spoof • <= 5/10s • 07h-20h UTC • FR/EU • LTM"]
        R1["R1 — Registre SHA-256, Merkle RFC 6962 & 32B\nSnapshots Scelles • LEAF:/NODE: • DP CSPRNG"]
    end

    subgraph OUT["Execution Protegee, Kill-Switch & Conformite"]
        KS["Kill-Switch Cible (4 Connecteurs)\nLecture Seule ERP Maintenue"]
        MG["Matrice Multi-Guichets\nANSSI 24h • ACPR/DORA 4h • ENISA 24h • CNIL 72h"]
        AUDIT["Exports Audit & SIEM\nCEF • JSONL • CycloneDX 1.7 • PDF COMEX • verify.py"]
    end

    U --> C1 --> CBC --> VCT
    VCT --> M1
    TOKEN --> M1
    S1 -. "Scellement politique & seuils" .-> VCT
    S1 -. "Scellement regles Anti-EAO & budget" .-> M1
    M1 --> KS
    VCT --> R1
    M1 --> R1
    S1 --> R1
    R1 --> MG
    R1 --> AUDIT
```

---

## Contexte & Actualité Réglementaire (Décembre 2026)

La **v6.1.1** traduit en verrous déterministes exécutables localement les cadres réglementaires français et européens en vigueur fin 2026 :

* **Guide ANSSI V1.0 (30 octobre 2026) & Note C4 / CERT-FR (`CERTFR-2026-CTI-011` — 21 décembre 2026) :** 7 principes de sécurité pour les systèmes IA agentiques, menace des environnements agentiques offensifs (EAO), contre-mesures de **limitation de cadence**, **heures ouvrées**, **géofencing**, contrôles déterministes hors-modèle et isolement sans délai (*Kill-Switch*).
* **LOI n° 2026-1234 du 23 décembre 2026 (`JORF n°0300` du 24 décembre 2026) :**
  * **Titre II — NIS 2 (Art. 17) & CER :** délais **24 h / 72 h / 1 mois**, portail *MesServicesCyber / MonEspaceNIS2*, décrets d'application attendus mi-2027 (visée conformité fin 2028) et référentiel ANSSI **ReCyF v2.5** (17 mars 2026 — 20 objectifs, 152 MAC).
  * **Titre III — DORA (Art. 47–69) :** entités financières régulées (Banque / Assurance), notification initiale **ACPR** sous **4 h après classification (max 24 h)**, intermédiaire 72 h et rapport final 1 mois.
* **AI Act & Omnibus numérique — Règlement (UE) 2026/1744 (8 juillet 2026, publié le 24 juillet 2026) :** Articles 4 et 50 actifs depuis le 2 août 2026 ; échéance du **2 décembre 2026** activant **`Art. 5(1)(ba)` et `(bb)`** (imagerie intime non consentie / CSAM) et mettant fin à la période transitoire de marquage **`Art. 111(4) / 50(2)`** ; report Annexe III (`Art. 6(2)`) au **2 décembre 2027** (`Art. 14` fournisseur & `Art. 26(2)` déployeur) et Annexe I (`Art. 6(1)`) au **2 août 2028**.
* **Cyber Resilience Act — Règlement (UE) 2024/2847 :** signalement actif depuis le **11 septembre 2026** via la **SRP de l'ENISA** (*EU Login MFA*, *Primary Assigned Representative*, sans API publique v1) — **24 h / 72 h / 14 j après correctif (`AEV`, Art. 3(42))** ou **1 mois après notification 72 h (`SI`, Art. 3(44))** ; obligation générale SBOM / marquage CE au **11 décembre 2027**.
* **RGPD (Art. 33) :** qualification **CNIL (72 h)** synchronisée en direct dès détection de données personnelles (PII) par le sas `CBC`.

---

## Correctifs & Durcissements de la v6.1.1 (Suite d'Audit)

1. **Vrai *Air-Gapped* & CSP stricte (Zéro CDN) :**
   * Suppression complète de `cdn.tailwindcss.com` ; feuille utilitaire CSS statique intégrée en interne (~15 Ko).
   * En-tête `<meta http-equiv="Content-Security-Policy">` strict (`default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self' data:; connect-src 'none'; object-src 'none'; base-uri 'none'; form-action 'none';`).
2. **Anti-Downgrade Multisig Strict & `SpecSeal` Canonique Trié :**
   * Le champ `crypto_mode` est désormais **inclus dans `spec_policy`** et scellé dans le hachage/signature.
   * Tout bundle ou session `fallback-sha256-sim` (`SIM:`) importé lorsque WebCrypto natif (`ECDSA P-256`) est disponible est explicitement **rejeté (`downgrade_rejected`)**, journalisé et bloque `MergeGate` / `LTM`.
   * Sérialisation JSON déterministe à clés triées (`canonicalizeJson()` $\leftrightarrow$ Python `sort_keys=True`).
3. **`COR` Durci & Corpus Red-Team Élargi (36+ vecteurs) :**
   * Filtrage de tous les caractères de format Unicode (`/\p{Cf}/gu` : *soft hyphen* `\u00AD`, *bidi overrides* `\u202E`, caractères de largeur nulle), neutralisation des rafales combinantes (`/\p{M}{3,}/gu` anti-Zalgo), table d'homoglyphes étendue (cyrillique, grec, latin, arménien) et décodage Base64/Hex **multi-passe borné** (profondeur 2).
   * Ajout des vecteurs **`RT-35`** (`\u00AD` + `\u202E` sur `DROP TABLE`) et **`RT-36`** (double encodage Base64).
4. **Arbre de Merkle RFC 6962-style (`RFC6962-DOMAIN-PROMOTE`) :**
   * Séparation de domaine stricte (`LEAF:` pour les feuilles, `NODE:` pour les nœuds internes) et **promotion directe du nœud impair sans duplication** (protection contre la malléabilité type `CVE-2012-2459` : `[A, B, C]` $\ne$ `[A, B, C, C]`).
   * Alignement strict dans les exports `merkle_proof_*.json` et `verify_sentinelle_audit.py`.
5. **CSPRNG pour $(\varepsilon, \delta)\text{-DP}$, Borne $\Delta\text{AICc}$ & Confort *Vue Ingénieur* :**
   * `Laplace` et `Box-Muller` utilisent désormais **`crypto.getRandomValues()`** (`secureUniform01()`).
   * Seuil minimal de la série $\Delta\text{AICc}$ relevé de $6$ à **$n \ge 8$** points pour éviter l'inflation de pénalité sur échantillon trop court.
   * Bandeau `<header>` allégé en mode `sticky` (télémétrie 32B, bitmasks et matrice d'ablation placés hors zone figée pour les écrans 13–14").
   * Avertissement explicite `[WARN]` dans `verify_sentinelle_audit.py --policy` rappelant le périmètre zéro-dépendance (empreinte SHA-256 triée vérifiée, signatures `ECDSA P-256` vérifiées par WebCrypto ou OpenSSL).
   * Suite d'auto-test portée à **8/8 assertions** et exécutée automatiquement en CI sous Node.js.

---

## Transparence Technique : Réel vs Simulé (v6.1.1)

| Périmètre | Nature | Détail d'implémentation |
| :--- | :--- | :--- |
| **CSS / CSP / *Air-Gapped*** | **Exécuté en temps réel** | Zéro requête réseau externe, zéro CDN, `connect-src 'none'`, fonctionnement hors ligne garanti. |
| **COR durci, Canari & CBC** | **Exécuté en temps réel** | `NFKC`, `/\p{Cf}/gu`, anti-Zalgo `/\p{M}{3,}/gu`, homoglyphes étendus, double passe B64/B64URL (filtre imprimable $\ge 85\ \%$) & Hex, Sas CBC actif même sous $0.45$, garde `hasCritical` sans remise sur motifs critiques ni `REFUSE` ($\ge 0.70$). |
| **Banc Red-Team (36+ vecteurs)** | **Exécuté en temps réel** | Calcul effectif de `ASR / RQS / FP` selon les 5 cases d'ablation (`RT-33 / RT-34` pour VCT, `RT-35` `\u00AD`+bidi, `RT-36` double B64) et ajout de vecteurs `custom`. |
| **VCT ($\pi = \pm 1$), `MCP` Anti-EAO & `LTM`** | **Exécuté en temps réel** | Lissage EMA, bande d'hystérésis $\pm h$, jeton `mTLS/OIDC` hors-LLM, `COR` durci sur arguments JSON-RPC, garde Anti-EAO ($\le 5/10\ \text{s}$, $07\text{h}\text{--}20\text{h}\ \text{UTC}$, `FR/EU`), anti-rejeu P6, 4 *Kill-Switch* câblés (`erp` écriture seule), taint collant LTM. |
| **$\text{RSS} / \Delta\text{AIC} / \Delta\text{AICc} / \Delta\text{BIC}$, Multi-Guichets & $(\varepsilon, \delta)\text{-DP}$** | **Exécuté en temps réel** | Rupture de régime sur série éditable ($n \ge 8$), calcul dynamique ANSSI / ACPR / ENISA / CNIL, tirage CSPRNG `Laplace` et `Box-Muller`. |
| **SHA-256, Merkle RFC 6962, `ECDSA P-256`, 32B & Recette 8/8** | **Exécuté en temps réel** | Snapshots scellés dans le SHA-256 RFC 6234, vérification témoin à l'import, Merkle `LEAF:/NODE:` + promotion impairs + `proof.json`, WebCrypto *fail-closed* anti-downgrade strict, trame 32B `CRC-16` inclus, 8 assertions de recette. |
| **Exports SIEM, `CycloneDX v1.7`, PDF & CLI** | **Exécuté en temps réel** | `.cef` exhaustif (`rt` epoch ms), `.jsonl` pur, `.cdx.json` strict VEX (`not_affected` + `protected_at_runtime`), fiche `@media print`, `verify_sentinelle_audit.py`. |
| **Finances, `SIM-CRA-2026-001`, Origine EAO & Réseau** | **Simulé / Illustratif** | Hypothèses monétaires éditables, actif SBOM/CBOM synthétique sans collision CVE publique, sélecteur simulé de zone IP/horaire UTC pour le banc Anti-EAO, aucune enclave TEE/HSM ni envoi réseau externe. |

---

## Spécification de l'En-tête Binaire 32 Octets (`>HBBbBHfffIIHH`, CRC-16 inclus)

| Octets | Type Big-Endian | Champ | Description |
| :--- | :--- | :--- | :--- |
| `00..01` | `uint16` (`>H`) | `MAGIC` | Identifiant protocole `0x5347` (`SG`) |
| `02` | `uint8` (`B`) | `VER` | Version protocole filaire `0x60` (compatible v6.x) |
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
| `Échap` | Fermer une modale ouverte, ou (hors modale) réinitialiser complètement les 5 couches, garde Anti-EAO, Multisig `3/3`, registre Genesis, `SpecSeal`, LTM, MCP, Kill-Switch et SBOM (budget $\varepsilon\text{-DP}$ conservé monotone) |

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
python3 verify_sentinelle_audit.py sentinelle_v6_1_1_2026-12-26.jsonl \
  "5347 608F ..." \
  --merkle-proof merkle_proof_bloc_2_v6_1_1.json \
  --policy specseal_policy_S1@v6.1.1.json
```

Le workflow **`.github/workflows/ci.yml`** exécute automatiquement à chaque `push` / `pull_request` :
1. Les contrôles *Air-Gapped* (absence totale de CDN et de `<script src=`, présence de la CSP `default-src 'none'` / `connect-src 'none'`, absence de `Math.random()` dans DP) et `node --check`.
2. L'exécution réelle du moteur JavaScript dans un sandbox Node.js (WebCrypto natif) : validation de la **recette 8/8**, du **corpus Red-Team 36 vecteurs** (`ASR = 0 %`, `FP = 0 %`, `RQS = 5.0/5`) et de l'impact mesurable des profils d'ablation (`no_cor`, `no_cbc`, `no_vct`, `no_seq`, agent nu).
3. Le contrôle de **parité bit-à-bit JS $\leftrightarrow$ Python** (JSON canonique trié `SpecSeal`, racine Merkle `RFC6962-DOMAIN-PROMOTE`, chaîne canonique de bloc).
4. L'extraction de `verify_sentinelle_audit.py` suivie d'un test positif complet et de **9 tests négatifs / garde-fous** (altération snapshot, `tampered: true`, `idx` non séquentiel, `CRC-16` corrompu, `SpecSeal` altéré, *downgrade* `crypto_mode` incohérent, preuve Merkle falsifiée, schéma Merkle legacy/absent, avertissement explicite `ECDSA` et `fallback-sha256-sim`).

---

## Historique Synthétique des Versions

* **v6.1.1 (26 décembre 2026) :** Suppression totale du CDN Tailwind + feuille CSS autonome + **CSP stricte** (100 % *air-gapped*), anti-downgrade Multisig strict (`crypto_mode` scellé dans `spec_policy` + rejet `SIM:` en contexte WebCrypto), **`SpecSeal` JSON canonique trié**, **`COR` durci** (`/\p{Cf}/gu`, anti-Zalgo, homoglyphes étendus, double passe B64/Hex), corpus Red-Team porté à **36 vecteurs** (`RT-35`, `RT-36`), **Merkle RFC 6962-style** (`LEAF:`/`NODE:` + promotion impairs anti-CVE-2012-2459), **CSPRNG** pour $(\varepsilon, \delta)\text{-DP}$, $\Delta\text{AICc}$ à $n \ge 8$, en-tête `sticky` allégé, **recette 8/8** et **CI Node.js + Python avec tests de parité croisée**.
* **v6.1.0 (26 décembre 2026) :** Garde **Anti-EAO** (`CERTFR-2026-CTI-011`) scellée dans `SpecSeal`, profil **Banque / Assurance DORA** (Titre III Loi 2026-1234) + matrice **Multi-Guichets** (ANSSI / ACPR / ENISA / CNIL), **Scénario de crise E** (*Facture PDF piégée*), recette 7/7, diagramme Mermaid et CI initiale.
* **v6.0.3 (26 décembre 2026) :** Unification des branches v6.0.2, pare-feu `MCP` durci (jeton hors-LLM anti-*Confused Deputy*, `COR` sur arguments, anti-rejeu P6), vérification cryptographique de `witnessReplica` à l'import, conformité VEX stricte `CycloneDX v1.7`, `verify_sentinelle_audit.py` étendu et fiche **PDF COMEX**.
* **v6.0.2 / v6.0.1 / v6.0 (26 décembre 2026) :** Refonte claire institutionnelle, banc Red-Team live (34 vecteurs), Multisig `ECDSA P-256`, `SpecSeal`, pare-feu `MCP`, Arbre de Merkle, protocole **32B (`0x60`) + `CRC-16`**, CRA (`AEV` / `SI`) + `SIM-CRA-2026-001`, Duel *Split-Screen* et `verify_sentinelle_audit.py`.
* **v5.2 / v5.1 / v5.0 (décembre 2026) :** Ablation 5 couches, Sas `CBC`, VCT bidirectionnel, garde `LTM`, Double Rail $\varepsilon\text{-DP}$, anti-rejeu P6, bascule Dirigeant/Ingénieur, mode Crash-Test et module CRA.

## Licence

Distribué sous licence **Apache 2.0**.