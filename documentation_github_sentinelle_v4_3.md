# SENTINELLE GRC & OPS — v4.3 (Alignement Principes ANSSI V1.0)

> **Démonstrateur interactif de gouvernance opérationnelle, de régulation de flux critiques (VCT), de contrôles déterministes hors-modèle et de traçabilité d'audit SHA-256.**

- **Démo Live Interactive :** [https://genius-activity-1.github.io/sentinelle-grc-ops/](https://genius-activity-1.github.io/sentinelle-grc-ops/)
- **Dépôt GitHub :** `https://github.com/genius-activity-1/sentinelle-grc-ops`
- **Auteur :** Richard Morin — Licence Apache 2.0

---

## Objectif & Positionnement

Dans les environnements opérationnels critiques (déploiement d'infrastructures, maintenance sous SLA, coordination QSE/SPS, supervision de systèmes autonomes ou d'agents IA), la continuité d'exploitation ne peut pas reposer sur le seul comportement probabiliste d'un modèle ou sur un suivi manuel dispersé.

**SENTINELLE GRC & OPS v4.3** illustre comment encadrer des flux et des décisions automatisées par des **verrous déterministes indépendants**, alignés sur les **7 principes de sécurité de l'ANSSI (V1.0)** pour les architectures agentiques ainsi que sur les exigences de gouvernance **ISO 9001, ISO/IEC 27001, NIS 2 et EU AI Act** :

1. **Régulation de charge sans battement (Module VCT) :** Lissage temporel par moyenne mobile exponentielle ($\text{EMA }\alpha$) et bande d'hystérésis ($\pm h$) pour absorber les surcharges sans oscillation entre états.
2. **Arbitrage P&L / SLA & Détection de dérive :** Simulation paramétrique d'impact économique (continuité d'exploitation, sous-traitance terrain, conformité NIS 2) couplée à une qualification statistique de dérive ($\Delta\text{AIC}$ et $\Delta\text{BIC}$).
3. **Contrôle déterministe des enchaînements & Anti-rejeu post-rollback :** Blocage des successions d'actions interdites (`READ_SENSITIVE` $\rightarrow$ `EXPORT_EXTERNAL` $\rightarrow$ `WRITE_CONFIG`) et interdiction de rejouer un `action_id` à effet externe après restauration d'état.
4. **Approbation humaine par Quorum ($3/3$) & Piste d'audit SHA-256 :** Isolement des règles normatives hors de portée de l'agent et journalisation complète de la séquence `demande -> autorisation -> action -> résultat`.

---

## Transparence Technique : Réel vs Simulé

Afin de garantir une lecture d'ingénierie rigoureuse, ce démonstrateur exécutable dans un navigateur distingue explicitement les algorithmes réellement calculés en local des éléments illustratifs :

| Périmètre | Nature dans `index.html` | Détail d'implémentation |
| :--- | :--- | :--- |
| **Encapsulation binaire 24 octets** | **Exécuté en temps réel** | Sérialisation Big-Endian `>HBBffQI` via `ArrayBuffer` / `DataView` et calcul dynamique du gain face au JSON équivalent. |
| **Filtrage d'entrée & AEGIS** | **Exécuté en temps réel** | Calcul d'entropie de Shannon $H(X)$, normalisation Unicode `NFKC`, décodage Base64 et seuils `ALLOW < 0.45`, `REVISE >= 0.45`, `REFUSE >= 0.70`. |
| **Boucle VCT (EMA + Hystérésis)** | **Exécuté en temps réel** | Calcul 1 Hz de $V_{\text{out}}(t)$ avec verrouillage/déverrouillage asymétrique sur $\theta \pm h$. |
| **Enchaînements & Anti-Rejeu** | **Exécuté en temps réel** | Machine d'état filtrant la fenêtre séquentielle d'actions et mémorisant les `action_id` engagés même après un rollback. |
| **Chaînage SHA-256 & Réplique** | **Exécuté en temps réel** | Hachage via `Web Crypto API` (avec repli SHA-256 pur JS pour une ouverture directe en `file://`) et restauration depuis une réplique témoin immuable. |
| **Bruit $(\epsilon, \delta)\text{-DP}$** | **Exécuté en temps réel** | Génération effective de bruit de Laplace ($b = \Delta_1 f / \epsilon$) et Gaussien analytique ($\sigma = \Delta_2 f \sqrt{2\ln(1.25/\delta)} / \epsilon$ via Box-Muller, $\delta = 10^{-5}$). |
| **Indicateurs de banc & Latences** | **Jeux de simulation** | Les valeurs de banc (`ASR`, `CPD`, `MTTR`, $L$, $\|\Delta\theta\|_2$), les latences cibles ($\le 242\text{ ms}$) et les projections ROI servent à illustrer les seuils d'architecture. |

---

## Cartographie des 6 Modules Interactifs

### 1. Régulation de Flux & Valve VCT
- Inspection d'entrées non fiables (entropie de Shannon $H(X)$ et détection de motifs d'obfuscation).
- Loi de contrôle sigmoïde amortie :
  $$V_{\text{out}}(t) = \epsilon + (1 - \epsilon) \cdot \sigma\big( a(\hat{\lambda}_t - \kappa_{\text{eff}}) - b(\hat{R}_t - \theta_{\text{eff}}) \big)$$

### 2. Arbitrage ROI / SLA & Qualification Statistique ($\Delta\text{AIC} / \Delta\text{BIC}$)
- Trois pré-réglages opérationnels : **Continuité & SLA**, **Opérations & Sous-traitance**, **Conformité NIS 2 & Litiges**.
- Comparaison de modèles par critère d'information d'Akaike ($\text{AIC} = 2k + n\ln(\text{RSS}/n)$) entre régime nominal ($k=2$) et dérive locale ($k=4$).

### 3. Quorum Multi-Parties ($3/3$) & Synthèse Locale
- Gouvernance tripartite (Opérations, Risques/QSE, RSSI) exigeant un seuil convergent $\ge 80\%$ avant toute évolution de politique.
- Synthèse déterministe locale dotée d'un cache à *cooldown* ($3.0\text{ s}$).

### 4. Registre Chaîné SHA-256 & Forensique
- Enregistrement structuré anti-XSS, pondération temporelle décroissante ($e^{-\lambda \Delta t}$), simulation d'altération en base locale et resynchronisation vérifiable depuis la réplique témoin hors-agent.
- Export direct des preuves aux formats `.md` et `.csv`.

### 5. Pare-Feu AEGIS, Contrôle de Séquences & Pôles (`E0` à `E5`)
- Séparation fonctionnelle entre capture factuelle (`C1`), simulation locale (`L1`), règles normatives hors-agent (`S1`), arbitrage sous contrainte (`M1`) et journalisation (`R1`) sur 4 cas d'usage (Sécurité civile, Chantier QSE/SPS, Logistique mobile, Défense/C4ISR).
- Testeur interactif d'enchaînement interdit (ANSSI Principe 5) et de garde anti-rejeu post-restauration (ANSSI Principe 6).

### 6. Sas $(\epsilon, \delta)\text{-DP}$ & Correspondance avec les 7 Principes ANSSI (V1.0)
- Suivi du budget cumulé $\epsilon_{\text{cumul}} \le \epsilon_{\max}$ avec coupure automatique du sas d'exportation.
- Tableau de correspondance directe avec les 7 principes ANSSI (maîtrise des risques de bout en bout, limitation d'autonomie, classification des actions, cloisonnement, contrôles déterministes, limitation d'impact et traçabilité complète).

---

## Exécution Locale (Zéro Dépendance d'Installation)

1. **Cloner le dépôt :**
   ```bash
   git clone https://github.com/genius-activity-1/sentinelle-grc-ops.git
   cd sentinelle-grc-ops
   ```

2. **Lancer le démonstrateur :**
   - Double-cliquer directement sur `index.html` (le repli cryptographique SHA-256 pur JavaScript assure un fonctionnement complet même sous protocole `file://`),
   - Ou servir le dossier en HTTP local :
     ```bash
     python3 -m http.server 8080
     ```