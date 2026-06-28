# DAR2 — Déploiement d'une Infrastructure Web Multi-Site (DNS & LAMP)

**Université Gaston Berger de Saint-Louis — L3 Informatique Réseaux**
**Architecture TCP/IP — Enseignant : M. Maissa Mbaye**
**Auteur : Ousmane SANE (P331134) — Année académique 2025/2026**

---

## Objectif du projet

Simuler un environnement d'hébergement web professionnel capable de gérer plusieurs identités numériques distinctes sur une même infrastructure physique, en combinant :

- Un **serveur DNS** local (BIND9) résolvant deux noms de domaine
- Un **serveur web LAMP** (Apache, MySQL, PHP) hébergeant deux sites isolés via les **Virtual Hosts**

Les deux sites déployés mettent en valeur les richesses du Sénégal :

| Site | CMS | Thème |
|---|---|---|
| `www.sine.sn` | WordPress | Histoire et culture de la région du Sine |
| `www.saloum.sn` | Drupal | Biodiversité du Delta du Saloum |

---

## Architecture réseau

```
                    Internet
                       │
                       ▼
              ┌─────────────────┐
              │  Poste Client   │
              │  172.21.89.10   │
              └────────┬────────┘
                       │
         ┌─────────────┴──────────────┐
         ▼                             ▼
┌──────────────────┐         ┌──────────────────┐
│   dns-server      │         │     web-srv      │
│  172.21.89.1      │         │   172.21.89.2     │
│  BIND9 (DNS)      │         │  Apache + PHP     │
│                    │         │  + MySQL (LAMP)   │
└────────────────────┘         └──────────────────┘
                                  │            │
                          /var/www/sine  /var/www/saloum
                          (WordPress)    (Drupal)
```

| Nom d'hôte | Rôle | OS | Adresse IP |
|---|---|---|---|
| dns-server | Serveur DNS (BIND9) | Ubuntu Server 20.04 | 172.21.89.1 |
| web-srv | Serveur Web (LAMP) | Ubuntu Server 20.04 | 172.21.89.2 |
| client | Poste de test | Ubuntu Desktop 22.04 | 172.21.89.10 |

---

## Stack technique

- **Réseau** : VirtualBox (réseau Host-Only 172.21.89.0/24)
- **DNS** : BIND9
- **Serveur Web** : Apache 2.4.66
- **Langage** : PHP 8.5.4
- **Base de données** : MySQL 8.4.9
- **CMS** : WordPress (latest) + Drupal 11.3.11

---

## Structure du dépôt

```
DAR2-Infrastructure-Web-MultiSite/
├── README.md
├── rapport/
│   └── Rapport_DAR2_Ousmane_Sane.docx
├── config/
│   ├── dns/
│   │   ├── named.conf.local
│   │   ├── db.sine.sn
│   │   └── db.saloum.sn
│   ├── apache/
│   │   ├── sine.sn.conf
│   │   └── saloum.sn.conf
│   └── netplan/
│       ├── dns-server-config.yaml
│       └── web-srv-config.yaml
└── screenshots/
    └── (captures d'écran des tests)
```

---

## Principales étapes de déploiement

1. **Configuration réseau** : attribution d'IPs fixes via Netplan sur les 3 machines virtuelles
2. **Serveur DNS** : configuration de BIND9 avec deux zones (`sine.sn`, `saloum.sn`)
3. **Stack LAMP** : installation et configuration d'Apache, PHP, MySQL
4. **Virtual Hosts** : isolation des deux sites au niveau Apache
5. **CMS** : installation de WordPress (sine.sn) et Drupal (saloum.sn)
6. **Tests** : vérification de la résolution DNS, de la connectivité et de l'isolation des sites

Le détail complet de chaque étape, avec les explications techniques et les captures d'écran, est disponible dans le [rapport complet](./rapport/Rapport_DAR2_Ousmane_Sane.docx).

---

## Résultats des tests

| Test | Résultat |
|---|---|
| Résolution DNS `www.sine.sn` → 172.21.89.2 | ✅ |
| Résolution DNS `www.saloum.sn` → 172.21.89.2 | ✅ |
| Isolation des Virtual Hosts | ✅ |
| Accessibilité des deux sites depuis le client | ✅ |

---

## Auteur

**Ousmane SANE**
Étudiant en L3 Informatique Réseaux — Université Gaston Berger de Saint-Louis
GitHub : [@ousmane33459](https://github.com/ousmane33459)
