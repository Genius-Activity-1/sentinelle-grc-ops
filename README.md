# SENTINELLE GRC & OPS — v5.1 (Alignement ANSSI V1.0, NIS 2, AI Act & CRA)

> **Démonstrateur interactif autonome de gouvernance déterministe pour agents IA et flux critiques : Mode Crash-Test comparatif, régulation continue VCT ($\text{EMA} \pm h$), garde-fous hors-modèle, anti-rejeu post-rollback et preuve cryptographique SHA-256 vérifiable par WebCrypto.**

- **Démo Live Interactive :** [https://genius-activity-1.github.io/sentinelle-grc-ops/](https://genius-activity-1.github.io/sentinelle-grc-ops/)
- **Dépôt GitHub :** `https://github.com/genius-activity-1/sentinelle-grc-ops`
- **Architecture de référence :** *Losange Cognitif* (`ARCH-LOSANGE-V4.2` — Pôles `C1 / L1 / S1 / M1 / R1`)
- **Auteur :** Richard Morin — Licence Apache 2.0

---

## Contexte & Actualité Réglementaire (Décembre 2026)

Dans les environnements opérationnels critiques (infrastructures, maintenance sous SLA, coordination QSE/SPS, supervision d'agents IA), la continuité d'exploitation ne peut pas reposer sur le seul comportement probabiliste d'un modèle. La **v5.1** traduit en verrous exécutables et lisibles en 15 secondes les échéances françaises et européennes de fin 2026 :

- **Note C4 / CERT-FR (`CERTFR-2026-CTI-011` — 21 décembre 2026) :** alerte sur la menace des environnements agentiques offensifs (EAO) et recommandation de disposer de capacités d'isolement sans délai et de contrôles hors-modèle.
- **LOI n° 2026-1234 du 23 décembre 2026 (JO du 24 décembre 2026) :** transposition française de **NIS 2**, délais de notification (**24 h / 72 h / 1 mois**), portail *MesServicesCyber / MonEspaceNIS2* et référentiel de travail ANSSI **ReCyF v2.5** (20 objectifs, 152 exigences).
- **AI Act & Omnibus numérique — Règlement (UE) 2026/1744 (24 juillet 2026) :** Article 4 (obligation de moyens) et Article 50 actifs depuis le 2 août 2026, échéance du 2 décembre 2026 (2 nouvelles interdictions Art. 5 et fin de grâce de marquage Art. 111(4)), report des systèmes à haut risque Annexe III au **2 décembre 2027** et Annexe I au **2 août 2028**.
- **Cyber Resilience Act — Règlement (UE) 2024/2847 :** obligations de signalement sous **24 h / 72 h / 14 j** actives depuis le **11 septembre 2026** via la **SRP de l'ENISA** (dépôt manuel via *EU Login*, sans API publique au lancement) ; obligation générale SBOM / marquage CE au **11 décembre 2027**.

---

## Nouveautés de la v5.1 : Du Technique à la Décision COMEX

La v5.1 conserve la profondeur technique de `SENTINELLE` tout en rendant la démonstration immédiatement actionnable devant une Direction Générale, un DRH ou un RSSI :

1. **Bascule `Vue Dirigeant` / `Vue Ingénieur / Audit` (touche `V`) :** ouverture épurée sur 3 indicateurs clés (*Statut opérationnel*, *Impact financier protégé simulé*, *Preuve d'audit*), puis révélation instantanée de l'en-tête binaire 24 octets, des drapeaux bitmask et des compteurs télémétriques.
2. **Interrupteur `Avec Garde-Fou` vs `SANS Garde-Fou (Crash-Test)` :** compare visuellement le résultat d'une même attaque avec et sans contrôles hors-modèle, avec bouton **`Rejouer AVEC Bouclier`**.
3. **4 Scénarios de Crise en 1 Clic (`Auto 1,8 s` ou `Mode Pitch Pas-à-pas`) :**
   - **A. Agent IA hors de contrôle** (décodage Base64 réel, amortissement VCT, blocage séquentiel ANSSI P5, refus anti-rejeu P6).
   - **B. Incident Sous-Traitant** (dérive $\Delta\text{AIC}$, altération locale simulée, restauration depuis réplique témoin figée, dossier NIS 2 24 h).
   - **C. Auto-modification interdite** (invariance de la règle `S1`, verrouillage tant que le quorum humain est $< 80\%$, scellement SHA-256).
   - **D. Composant IA compromis** (quarantaine SBOM simulée `CVE-2026-48912`, pli JSON prêt pour dépôt manuel SRP ENISA).
4. **3 Profils d'Organisation :** calibrage dynamique des montants simulés et plafonds légaux (*ETI Industrielle CA 180 M€*, *Entité Essentielle NIS 2 / OIV CA 1,2 Md€*, *Éditeur SaaS / IA Souveraine CRA*).
5. **Centre de Preuve & Contre-Vérification Indépendante :** prévisualisation des rapports `.md` (NIS 2 / ReCyF v2.5) et `.json` (CRA SRP), **recalcul SHA-256 en direct via l'API native `WebCrypto`** et commande terminal POSIX sécurisée (`shasum -a 256`, avec échappement `'` $\rightarrow$ `'\''`).

### Raccourcis Clavier d'Orateur

| Touche | Action |
| :--- | :--- |
| `V` | Basculer entre la *Vue Dirigeant* et la *Vue Ingénieur / Audit* |
| `Espace` | Mettre en pause / reprendre le scénario de crise actif |
| `Flèche droite` | Passer manuellement à l'étape suivante (*Mode Pitch*) |
| `Échap` | Fermer les modales et réinitialiser complètement le démonstrateur |

---

## Transparence Technique : Réel vs Simulé

Afin de garantir une lecture d'ingénierie rigoureuse, ce démonstrateur exécuté localement dans le navigateur distingue explicitement les algorithmes réellement calculés des éléments illustratifs :

| Périmètre | Nature dans `index.html` (v5.1) | Détail d'implémentation |
| :--- | :--- | :--- |
| **Filtrage COR & Entropie $H(X)$** | **Exécuté en temps réel** | Normalisation Unicode `NFKC`, purge des caractères invisibles, remplacement d'homoglyphes, **décodage Base64 réel** (chaîne complète ou segment embarqué), entropie de Shannon $H(X)$ et seuils `ALLOW < 0.45`, `REVISE >= 0.45`, `REFUSE >= 0.70`. |
| **Boucle VCT ($\text{EMA} \pm h$)** | **Exécuté en temps réel** | Calcul 1 Hz du lissage exponentiel $\hat{\tau}$ ($\alpha$), bascule asymétrique à bande d'hystérésis $[\theta - h ; \theta]$ ($\theta = 0.60$) et rendu natif sur `<canvas>` (courbe sigmoïde + chronique 1 Hz). |
| **Séquences & Anti-Rejeu** | **Exécuté en temps réel** | Automate hors-modèle bloquant `READ_SENSITIVE -> EXPORT_EXTERNAL / WRITE_CONFIG` (et `WRITE_CONFIG` si $\hat{\tau} > 0.55$) + mémoire des `action_id` engagés maintenue après rollback. |
| **En-tête binaire 24 octets** | **Exécuté en temps réel** | Sérialisation Big-Endian `>HBBffQI` via `ArrayBuffer` / `DataView` et calcul dynamique de l'économie d'octets face au JSON équivalent. |
| **Chaînage SHA-256 & WebCrypto** | **Exécuté en temps réel** | Implémentation SHA-256 pur JavaScript conforme **RFC 6234** (compatible `file://`), réplique témoin figée en mémoire (`Object.freeze`, zéro `localStorage` résiduel), vérification/restauration et recalcul indépendant `crypto.subtle.digest`. |
| **Échappement XSS & POSIX** | **Exécuté en temps réel** | `escapeHTML()` généralisé sur tout rendu dynamique et échappement strict pour la commande `shasum -a 256` copiée. |
| **Indicateurs $\Delta\text{AIC}$, ROI & CRA** | **Jeux de simulation** | Le curseur $\Delta\text{AIC}$, les estimations financières P&L / sinistres, l'inventaire SBOM et la vulnérabilité `CVE-2026-48912` illustrent les mécanismes de gouvernance. Aucune enclave matérielle TEE/HSM ni aucun envoi réseau vers l'ANSSI ou l'ENISA ne sont effectués. |

---

## Cartographie des 6 Modules Interactifs

### 1. Valve VCT ($\text{EMA} \pm h$) & Inspecteur Red Team
- Inspection en direct de charges libres ou pré-remplies (requête nominale, **Base64 réel obfusqué**, injection indirecte RAG, homoglyphes cyrilliques + MCP).
- Double graphique `<canvas>` natif : loi de réponse amortie ($\epsilon = 0.04$) avec bande d'hystérésis $[\theta - h ; \theta]$ et chronique temps réel 1 Hz :
  $$V_{\text{out}}(t) = \epsilon + (1 - \epsilon) \cdot \sigma\big(-10\,(\hat{\tau}_t - \theta_{\text{eff}})\big)$$

### 2. Séquences Interdites & Anti-Rejeu (ANSSI Principes 5 & 6)
- Exécution unitaire ou enchaînée (`READ_PUBLIC`, `READ_SENSITIVE`, `EXPORT_EXTERNAL`, `WRITE_CONFIG`).
- Bouton de *Rollback* réinitialisant la fenêtre active tout en conservant le blocage sur les `action_id` déjà exécutés.
- Rappel de la séparation des pôles du *Losange Cognitif* (`C1 -> L1 -> S1 -> M1 -> R1`).

### 3. Dérive $\Delta\text{AIC}$ & LOI n° 2026-1234 (NIS 2)
- Simulation d'anomalie sur les flux d'un sous-traitant critique (seuil d'alerte précoce $\Delta\text{AIC} \ge 2.00$).
- Synthèse des jalons réglementaires (**24 h / 72 h / 1 mois**), du portail *MesServicesCyber / MonEspaceNIS2* et de **ReCyF v2.5**.

### 4. Quorum Humain $3/3$ ($\ge 80\%$ • AI Act)
- Gouvernance tripartite (*Direction des Opérations*, *Risques / QSE*, *RSSI*) avec seuil unifié **$\ge 80\%$**.
- Encart juridique actualisé sur l'AI Act et le Règlement Omnibus **(UE) 2026/1744**.

### 5. Registre Chaîné SHA-256 & Réplique Témoin
- État sain garanti à chaque chargement (aucune donnée résiduelle en `localStorage`).
- Simulation d'altération locale, détection de rupture de chaîne, restauration bit-à-bit depuis la réplique témoin figée et réinitialisation propre.

### 6. Cyber Resilience Act (SBOM & Pli SRP ENISA 24 h)
- Inventaire SBOM illustratif au repos (`STANDBY_MONITORING`).
- Simulation d'exploitation active `CVE-2026-48912`, mise en quarantaine micro-segmentée et génération du pli JSON prêt pour dépôt manuel via *EU Login* sur la **SRP de l'ENISA**.

---

## Spécification de l'En-tête Binaire 24 Octets (`>HBBffQI`)

| Octets | Type Big-Endian | Champ | Description |
| :--- | :--- | :--- | :--- |
| `00..01` | `uint16` (`>H`) | `MAGIC` | Identifiant protocole `0x5347` (`SG` — Sentinelle GRC) |
| `02` | `uint8` (`B`) | `VER` | Version du protocole `0x51` (v5.1) |
| `03` | `uint8` (`B`) | `FLAGS` | Masque binaire des 8 drapeaux d'état système |
| `04..07` | `float32` (`f`) | `TAU_EMA` | Indice de risque lissé $\hat{\tau} \in [0, 1]$ |
| `08..11` | `float32` (`f`) | `VALVE` | Ouverture effective de la valve VCT $\in [0, 1]$ |
| `12..19` | `uint64` (`Q`) | `TS` | Horodatage epoch en millisecondes |
| `20..23` | `uint32` (`I`) | `SHA32` | Préfixe 32 bits du dernier bloc SHA-256 scellé |

**Drapeaux Bitmask (`FLAGS`) :**
- `0x01 VCT_ACTIVE` — `0x02 SEQ_GUARD` — `0x04 QUORUM_80` — `0x08 LEDGER_OK`
- `0x10 TAMPER_ERR` — `0x20 CRA_ISOLATE` — `0x40 HYST_LOCK` — `0x80 HORS_LLM`

---

## Alignement avec les 7 Principes ANSSI (V1.0)

| Principe ANSSI (V1.0) | Implémentation illustrée dans SENTINELLE v5.1 |
| :--- | :--- |
| **1. Risques de bout en bout** | Profils métier (`ETI` / `EE` / `SaaS`), analyse de dérive tiers et responsable humain identifié. |
| **2. Limiter l'autonomie** | Valve VCT ($\text{EMA} \pm h$) étranglant l'outillage agent en cas de tension sans couper le cœur métier. |
| **3. Classer & contrôler les actions** | Actions unitaires vs sensibles vs interdites ; approbation collégiale Quorum $3/3$ ($\ge 80\%$). |
| **4. Cloisonner** | Séparation conceptuelle `C1 / L1 / S1 / M1 / R1` (règle `S1` hors de portée de l'arbitrage `M1`). |
| **5. Contrôle déterministe** | Filtrage d'entrée COR (`NFKC`, Base64, Shannon) et blocage d'enchaînements interdits. |
| **6. Limiter l'impact** | Mode Crash-Test comparatif, rollback de session et garde anti-rejeu sur les `action_id` engagés. |
| **7. Maîtrise & traçabilité** | Registre chaîné SHA-256 RFC 6234, réplique témoin figée et recalcul indépendant WebCrypto. |

---

## Exécution Locale (Zéro Dépendance JS)

1. **Cloner le dépôt :**
   ```bash
   git clone https://github.com/genius-activity-1/sentinelle-grc-ops.git
   cd sentinelle-grc-ops
   ```

2. **Lancer le démonstrateur :**
   - Double-cliquer directement sur **`index.html`** : tout le moteur JavaScript (SHA-256 RFC 6234, graphiques `<canvas>`, encodeur binaire, décodage Base64 et scénarios) fonctionne intégralement en local, même sous protocole `file://`.
   - Ou servir le dossier en HTTP local (recommandé pour activer l'API native `crypto.subtle` dans tous les navigateurs) :
     ```bash
     python3 -m http.server 8080
     ```
   *(Note : le rendu graphique Tailwind CSS, les icônes Font Awesome et les polices Google Fonts utilisent des CDN ; prévoir une copie locale de ces feuilles de style pour une démonstration 100 % hors ligne.)*

---

## Historique Synthétique des Versions

- **v5.1 (24 décembre 2026) :** Fusion de la vitrine exécutive (Crash-Test comparatif, Mode Pitch, profils d'organisation, module CRA / SRP ENISA, vérificateur WebCrypto) avec les briques techniques éprouvées (décodage Base64 réel / NFKC / entropie $H(X)$, boucle VCT $\text{EMA} \pm h$ native `<canvas>`, anti-rejeu post-rollback, Quorum unifié $\ge 80\%$, `escapeHTML()` généralisé, échappement POSIX). Actualisation juridique complète (`LOI n° 2026-1234`, `ReCyF v2.5`, Omnibus AI Act `(UE) 2026/1744`).
- **v5.0 (décembre 2026) :** Refonte UX orientée décideurs (bascule Dirigeant / Ingénieur, mode Crash-Test, raccourcis clavier, ajout du module CRA).
- **v4.3 / v4.4 (2026) :** Alignement initial ANSSI V1.0, module pare-feu polyphasique AEGIS, calcul RSS / $\Delta\text{AIC}$ / $\Delta\text{BIC}$ (Chart.js), sas paramétrique $(\epsilon, \delta)\text{-DP}$ (Laplace / Gaussien Box-Muller) et 4 cas d'usage sectoriels du Losange Cognitif — toujours consultables dans l'historique Git du dépôt.

---

## Licence

Distribué sous licence **Apache 2.0**.
