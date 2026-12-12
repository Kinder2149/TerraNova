# PROJET_CONTEXTE — TerraNova

> Source de vérité absolue. Lire EN ENTIER avant toute action.
> Toute décision qui contredit ce fichier est interdite.
> Si une demande sort de ce cadre : poser UNE question avant d'agir.

**Famille** : Perso
**Dernière mise à jour** : 2026-11-24

---

## STATUT — fait foi pour les statuts (lu par Pilotage et par le tableau de mission)

```
STATUT DU PROJET : En pause
MISSION : aucune
REPRISE
  Fait : audit complet et corrections du 2026-03-14 closes ; retiré du portfolio le 2026-09-07 (section 8).
  Reste : décider si le prototype de colonie est repris.
  Prochaine action : Aucune : projet en pause (décision de Kinder, 2026-12-12) ; à sa reprise : reprendre le prototype de colonie (sauvegarde locale, économie de montée de niveau) ou le laisser en pause ?
  Branche : à vérifier
  Date : 2026-12-12
SERVICES : section 2
IDÉES PARQUÉES :
  - Buffs et effets bonus de production
  - Coûts et économie de montée de niveau
  - Persistance locale
  - Harmonisation Artisan / Personnage
  - [À faire] Réécrire le README
```

---

## 1. IDENTITÉ

| Champ | Valeur |
|---|---|
| Nom | TerraNova |
| Famille | Perso |
| Type | Mobile/multi-plateforme (Flutter) |
| Objectif (1 phrase) | Jeu de gestion de colonie : production de ressources, artisans affectés à des bâtiments, montée en niveau (XP), boucle de production par "tick". |
| Statut | En pause depuis le 14/03/2026 — dernière mission (« audit complet et corrections ») close, rien depuis. Un commit du 20/08/2026 a régénéré les plugins Flutter (linux/macos/windows) et ce fichier, sans aucun changement de code métier : la pause reste réelle |
| Utilisateurs | Aucun, prototype de jeu en développement |
| Dernière mise à jour | Dernier commit git : "chore: regeneration des plugins Flutter + contexte projet" (20/08/2026) — dernier commit de code métier réel : "Ajout profil développeur" (14/03/2026) |

---

## 2. STACK TECHNIQUE

**Frontend :** Flutter (SDK ^3.6.2), Dart, Material 3.

**Backend :** Aucun — tout en mémoire (voir `plan.md` : "Etat: tout en mémoire, aucun IO externe").

**Base de données :** Aucune persistance à ce stade (TODO listé : "Persistance locale (migrations pour rarity/producers)").

**Services externes :** Aucun.

**Services** : aucun

---

## 3. ARCHITECTURE

```
TerraNova/
├── lib/
│   ├── core/
│   │   ├── constants/   (constantes.dart, rarity_config.dart, xp_config.dart)
│   │   ├── managers/    (building_manager, domain_manager, population_manager, resource_transform_manager)
│   │   ├── models/      (base_element, batiment, ressource, personnage, domain, resource/rarity, xp/xp_stats)
│   │   ├── services/    (creation_service, data_init_service, loop_manager, name_service, production_service, xp_manager)
│   │   └── utils/
│   └── ui/screens/
│       ├── mapping/mapping_screen.dart
│       └── dev/ (dev_screen, tables/*, create/create_panel)
├── assets/dev_init.json
├── docs/archive/obsolete/personnage_artisan.dart   ← fichier obsolète déjà archivé par une session passée
└── docs/audit_cleanup.txt
```

**Services actifs :** ~28 fichiers `.dart` dans `lib/` — pas de compte de "modules" au sens de la méthode formalisé dans la doc existante (`plan.md`).

---

## 4. FONCTIONNALITÉS

**✅ Stables**
- Centralisation de la production (`ProductionService`)
- Rareté des ressources (`Rarity` + `RarityConfig`)
- Modèles enrichis (rareté, ressource produite, XP, Artisan)
- `LoopManager` (tick manuel/auto)
- UI de test production (`MappingScreen`, `DevScreen`)

**🚧 En cours**
- Aucune — dernière session close le 14/03/2026, rien de rouvert depuis.

**❌ Bugs connus**
- Aucun bug formalisé, mais `plan.md` liste des divergences déjà corrigées lors du dernier audit (préfixes d'IDs mixtes, libellés non centralisés) — à re-vérifier si le code a bougé depuis (il n'a pas bougé, dernier commit = 14/03).

**🔒 Hors scope**
- Persistance locale (pas construite)
- Buffs/effets bonus de production (TODO listé dans `plan.md`)
- Coûts et économie de level-up (`BuildingUpgradeService`, pas construit)

---

## 5. RÈGLES SPÉCIFIQUES AU PROJET

- Source de vérité du code : `lib/core/constants/constantes.dart` (IDs centralisés via `AppIds`, préfixes `pers-`, `bat-`, `res-`).

---

## 6. DÉCISIONS FIGÉES

| Date | Décision | Raison |
|---|---|---|
| | (aucune décision figée formellement actée avant cet audit — voir `plan.md` pour l'historique des corrections) | |

---

## 7. FICHIERS DE DOCUMENTATION

| Fichier | Statut | Note |
|---|---|---|
| PROJET_CONTEXTE.md | ✅ créé le 2026-08-06 | |
| README.md | ❌ boilerplate `flutter create` par défaut, jamais personnalisé | |
| plan.md | Présent — journal d'une mission d'audit (14/03/2026), pas un CHANGELOG standard | |
| docs\INSTALLATION_GUIDE.md | Rangé dans docs\ le 2026-11-10 — guide d'installation générique | à évaluer si toujours utile |
| docsrchive\installation_audit.md | Rangé dans docsrchive\ le 2026-11-10 — rapport ponctuel `flutter doctor` du 14/03/2026, obsolète (ex: état des licences Android à cette date) | candidat à l'archivage |
| installation_report.json | Présent — même nature que ci-dessus | candidat à l'archivage |
| docsrchive\profil_developpeur_keamder.md | Rangé dans docsrchive\ le 2026-11-10 — profil développeur généré automatiquement à partir du projet | hors-sujet pour ce fichier, doublon potentiel avec le profil Kinder global (`~/.claude/projects/V--DEV/memory/user_kinder.md`) |

**Mise à jour du 2026-11-10 : 3 fichiers rangés dans docs\, il reste 5 .md (README, plan, CLAUDE, PROJET_CONTEXTE, CHANGELOG).**

**(ancien constat)** ⚠️ Dépassement de la règle "5 fichiers .md max"** : le projet en compte déjà 6 avant même ce fichier (README, plan, INSTALLATION_GUIDE, installation_audit, profil_developpeur_keamder) — 7 avec PROJET_CONTEXTE.md.

---

## 8. SESSION EN COURS

**Graphify :** ☑ Initialisé le 2026-09-07 (`graphify-out/GRAPH_REPORT.md`) dans le cadre d'un audit de reprise avant mise à jour du portfolio
**Objectif de la session :** Confirmer objectivement le statut "en pause" avant de retirer le projet du portfolio
**Résultat fin de session :** Confirmé — code non touché depuis le 14/03/2026 (le commit du 20/08 n'est qu'une régénération mécanique de plugins), et le jeu reste un prototype technique de la boucle de production (tick), sans persistance ni économie de progression : pas un jeu jouable au sens présentable. **Décision : retiré du portfolio** (`V:\DEV\PROJETS\applications_web\portfolio`).

---

## 9. BACKLOG

1. **Nettoyage documentaire prioritaire** : `installation_audit.md` et `installation_report.json` sont des rapports ponctuels périmés (état `flutter doctor` du 14/03) — à déplacer en archive ou supprimer pour redescendre sous la limite de 5 fichiers `.md`.
2. `profil_developpeur_keamder.md` fait doublon conceptuel avec le profil Kinder global tenu dans la mémoire Claude Code — à archiver ici, la source de vérité du profil est ailleurs.
3. `README.md` resté au boilerplate Flutter par défaut — à réécrire si le projet reprend.
4. Aucun `CHANGELOG.md` — `plan.md` en tient lieu de façon informelle pour une seule mission ; à formaliser si le projet reprend au-delà de cette mission unique.
5. Aucun `graphify-out/` — à initialiser avant toute reprise de fond (28 fichiers Dart, architecture en couches déjà présente).
6. Reprendre la lecture de la section 10 (TODO) de `plan.md` avant toute nouvelle mission — plusieurs chantiers y sont déjà identifiés (buffs, économie de level-up, persistance, harmonisation Artisan vs Personnage).

### Sorti du bloc STATUT le 2026-12-12
```
STATUT DU PROJET : En pause
MISSION : Audit complet et corrections (2026-03-14) — Close
REPRISE : décider si le prototype de colonie est repris ; si oui, ajouter la sauvegarde locale et l'économie de montée de niveau (voir section 10 de plan.md)
IDÉES PARQUÉES :
  - Buffs et effets bonus de production
  - Coûts et économie de montée de niveau
  - Persistance locale
  - Harmonisation Artisan / Personnage
  - [À faire] Réécrire le README
*(Bloc ajouté le 2026-10-30, validé par Kinder.)*
```