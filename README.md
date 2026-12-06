# Acuvera Clinical — CRO Indépendant en Afrique

[![Live Production](https://img.shields.io/badge/Production-Vercel-000000?style=for-the-badge&logo=vercel)](https://acuvera-clinical.vercel.app/)
[![Languages](https://img.shields.io/badge/Langues-FR%20%7C%20EN%20%7C%20PT-003366?style=for-the-badge)](#fonctionnalités-clés)
[![ICH-GCP](https://img.shields.io/badge/Standards-ICH--GCP%20E6(R3)-C9A961?style=for-the-badge)](#)

Site vitrine institutionnel d'**Acuvera Clinical**, organisation de recherche sous contrat (**CRO**) indépendante spécialisée dans la surveillance, la coordination et la gestion d'essais cliniques en Afrique.

🌐 **Site en ligne :** [https://acuvera-clinical.vercel.app/](https://acuvera-clinical.vercel.app/)

---

## Fonctionnalités Clés

- **Hero Multi-Slides Immersif :** 3 diapositives plein écran (vidéo clinique + visuels haute résolution), barre de progression animée, navigation fluide et CTAs orientés conversion.
- **Multilingue Complet (`FR` / `EN` / `PT`) :** Traduction intégrale en **Français**, **Anglais** et **Portugais** (Afrique francophone, anglophone et lusophone), sélecteur visible sur Desktop et Mobile, avec persistance via `localStorage`.
- **Mode Clair & Mode Sombre :** Bascule fluide avec contrastes conformes **WCAG AA** et sauvegarde automatique de la préférence utilisateur.
- **Architecture Interactive Sans Dépendances :**
  - **Drawers Services détaillés** (objectifs, bénéfices, KPIs et prise de contact WhatsApp contextualisée).
  - **Carrousel & Modale des Centres Partenaires** avec fiche détaillée et carte Google Maps intégrée.
  - **Drawers Légaux multilingues** (Confidentialité, CGU, Cookies).
  - **Formulaire de contact** avec validation temps réel et notifications multilingues.
- **Responsive Multi-Écrans :** Optimisé pour Desktop (`1440px+`), petits laptops (`1100px`), tablettes et mobiles (`360px`–`430px`), sans débordement horizontal.
- **SEO & Métadonnées Structurées :** Balises Open Graph (`fr_FR`, `en_US`, `pt_PT`, `pt_BR`), Twitter Card, JSON-LD `MedicalOrganization`, `robots.txt` et `sitemap.xml`.

---

## Structure du Projet

```text
acuvera-clinical/
├── index.html          # Application vitrine complète (HTML5, CSS3, Vanilla JS, i18n FR/EN/PT)
├── robots.txt          # Directives d'indexation moteurs de recherche
├── sitemap.xml         # Plan du site SEO
├── README.md           # Documentation du projet
└── assets/
    ├── favicon/        # Icônes multi-plateformes & manifest PWA
    ├── images/         # Logos, visuels des sites cliniques et image Open Graph
    └── vidéo/          # Vidéo d'arrière-plan du Hero (vid1.mp4)
```

---

## Lancer le Projet en Local

Aucune étape de build ou dépendance Node n'est requise.

```bash
# Cloner le dépôt
git clone https://github.com/Nadroj-ciol/Acuvera-clinical.git
cd Acuvera-clinical

# Lancer un serveur local (recommandé pour la vidéo, les polices et le stockage local)
python3 -m http.server 8080
```

Ouvrez ensuite [http://localhost:8080](http://localhost:8080) dans votre navigateur.

---

## Déploiement

Le projet est déployé automatiquement en continu sur **Vercel** à chaque push sur la branche `main`.

---

## Feuille de Route Recommandée

- **Backend Formulaire / RFP :** Connecter le formulaire de contact à un service d'envoi réel (Formspree, Web3Forms ou API serverless Vercel) avec qualification de protocole (Phase I–IV, aire thérapeutique, pays cibles).
- **Modularisation :** Découper `index.html` en fichiers séparés (`css/styles.css`, `js/i18n.js`, `js/main.js`) à mesure que de nouvelles pages (études de cas, publications, portail investigateurs) sont ajoutées.
- **Optimisation Médias :** Convertir les images `.jpeg` en `.webp` / `.avif` et compresser `vid1.mp4` avec une image `poster` pour maximiser le score Lighthouse.

---

## Crédits

Conçu et développé par **[LaboGraphie](https://labographie-web.vercel.app)**.
