# Graph Report - V:\DEV\PROJETS\applications_web\TerraNova  (2026-09-07)

## Corpus Check
- Corpus is ~32,806 words - fits in a single context window. You may not need a graph.

## Summary
- 421 nodes · 487 edges · 39 communities detected
- Extraction: 98% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 7 edges (avg confidence: 0.78)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_build dispose|build dispose]]
- [[_COMMUNITY_monnaie_service.dart addNovas|monnaie_service.dart addNovas]]
- [[_COMMUNITY_Domain _isProducteur|Domain _isProducteur]]
- [[_COMMUNITY_dartmath xp_config.dart|dart:math xp_config.dart]]
- [[_COMMUNITY_dartasync rarity_config.dart|dart:async rarity_config.dart]]
- [[_COMMUNITY_mapping_screen.dart AlertDialog|mapping_screen.dart AlertDialog]]
- [[_COMMUNITY_flutter 14032026|flutter 14/03/2026]]
- [[_COMMUNITY_Create Destroy|Create Destroy]]
- [[_COMMUNITY_.base_element.dart .batiment.dart|./base_element.dart ./batiment.dart]]
- [[_COMMUNITY_population_manager.dart ArgumentError|population_manager.dart ArgumentError]]
- [[_COMMUNITY_ressources_table.dart _artisanCountForResource|ressources_table.dart _artisanCountForResource]]
- [[_COMMUNITY_my_application.cc my_application_activate|my_application.cc my_application_activate]]
- [[_COMMUNITY_constantes.dart AppDimens|constantes.dart AppDimens]]
- [[_COMMUNITY_préfixes lib|préfixes lib/]]
- [[_COMMUNITY_AppDelegate.swift AppDelegate|AppDelegate.swift AppDelegate]]
- [[_COMMUNITY_main.dart build|main.dart build]]
- [[_COMMUNITY_FlutterWindow MessageHandler|FlutterWindow MessageHandler]]
- [[_COMMUNITY_GeneratedPluginRegistrant.java GeneratedPluginRegistrant|GeneratedPluginRegistrant.java GeneratedPluginRegistrant]]
- [[_COMMUNITY_RunnerTests.swift RunnerTests|RunnerTests.swift RunnerTests]]
- [[_COMMUNITY_handle_new_rx_page __lldb_init_module|handle_new_rx_page __lldb_init_module]]
- [[_COMMUNITY_xp_stats.dart copyWith|xp_stats.dart copyWith]]
- [[_COMMUNITY_MainFlutterWindow.swift MainFlutterWindow|MainFlutterWindow.swift MainFlutterWindow]]
- [[_COMMUNITY_CreateAndAttachConsole GetCommandLineArguments|CreateAndAttachConsole GetCommandLineArguments]]
- [[_COMMUNITY_MainActivity.kt MainActivity|MainActivity.kt MainActivity]]
- [[_COMMUNITY_base_element.dart BaseElement|base_element.dart BaseElement]]
- [[_COMMUNITY_fl_register_plugins generated_plugin_registrant.cc|fl_register_plugins generated_plugin_registrant.cc]]
- [[_COMMUNITY_main.cc main|main.cc main]]
- [[_COMMUNITY_RegisterGeneratedPlugins GeneratedPluginRegistrant.swift|RegisterGeneratedPlugins GeneratedPluginRegistrant.swift]]
- [[_COMMUNITY_RegisterPlugins generated_plugin_registrant.cc|RegisterPlugins generated_plugin_registrant.cc]]
- [[_COMMUNITY_wWinMain main.cpp|wWinMain main.cpp]]
- [[_COMMUNITY_GeneratedPluginRegistrant.h|GeneratedPluginRegistrant.h]]
- [[_COMMUNITY_Runner-Bridging-Header.h|Runner-Bridging-Header.h]]
- [[_COMMUNITY_rarity.dart|rarity.dart]]
- [[_COMMUNITY_generated_plugin_registrant.h|generated_plugin_registrant.h]]
- [[_COMMUNITY_my_application.h|my_application.h]]
- [[_COMMUNITY_generated_plugin_registrant.h|generated_plugin_registrant.h]]
- [[_COMMUNITY_resource.h|resource.h]]
- [[_COMMUNITY_utils.h|utils.h]]
- [[_COMMUNITY_win32_window.h|win32_window.h]]

## God Nodes (most connected - your core abstractions)
1. `package:terranova/core/constants/constantes.dart` - 14 edges
2. `package:terranova/core/models/domain.dart` - 12 edges
3. `package:terranova/core/models/xp/xp_stats.dart` - 11 edges
4. `package:flutter/material.dart` - 9 edges
5. `package:terranova/core/models/batiment.dart` - 9 edges
6. `package:terranova/core/models/ressource.dart` - 8 edges
7. `package:terranova/core/models/personnage.dart` - 7 edges
8. `package:terranova/core/managers/domain_manager.dart` - 7 edges
9. `AppDelegate` - 6 edges
10. `Create()` - 6 edges

## Surprising Connections (you probably didn't know these)
- `README.md — boilerplate Flutter par défaut ("A new Flutter project")` --rationale_for--> `WHY : accumulation de documents ponctuels (audits, rapports d'installation) non nettoyés après usage, dépassant la limite méthodologique de 5 fichiers .md`  [AMBIGUOUS]
  README.md → PROJET_CONTEXTE.md
- `Aucun backend — tout en mémoire, aucune persistance` --references--> `TODO plan.md : buffs/effets bonus, économie de level-up (BuildingUpgradeService), persistance locale, harmonisation Artisan vs Personnage`  [EXTRACTED]
  PROJET_CONTEXTE.md → plan.md
- `Fonctionnalités stables : ProductionService, Rarity/RarityConfig, modèles enrichis, LoopManager, UI MappingScreen/DevScreen` --rationale_for--> `WHY : le jeu est un prototype fonctionnel minimal — boucle de production (tick) et UI de test opérationnelles, mais sans persistance, sans économie de progression, sans buffs — donc jouable en mémoire seulement, pas un jeu complet`  [INFERRED]
  PROJET_CONTEXTE.md → plan.md
- `Hors scope : persistance locale, buffs/effets bonus, économie de level-up (BuildingUpgradeService)` --references--> `TODO plan.md : buffs/effets bonus, économie de level-up (BuildingUpgradeService), persistance locale, harmonisation Artisan vs Personnage`  [EXTRACTED]
  PROJET_CONTEXTE.md → plan.md
- `Hors scope : persistance locale, buffs/effets bonus, économie de level-up (BuildingUpgradeService)` --rationale_for--> `WHY : le jeu est un prototype fonctionnel minimal — boucle de production (tick) et UI de test opérationnelles, mais sans persistance, sans économie de progression, sans buffs — donc jouable en mémoire seulement, pas un jeu complet`  [INFERRED]
  PROJET_CONTEXTE.md → plan.md

## Communities

### Community 0 - "build dispose"
Cohesion: 0.04
Nodes (47): create/create_panel.dart, dart:convert, dispose, LoopManager, LoopTickEvent, start, stop, build (+39 more)

### Community 1 - "monnaie_service.dart addNovas"
Cohesion: 0.05
Nodes (37): addNovas, Domain, _findNovas, getNovas, MonnaieService, _Actions, _BatimentForm, _BatimentFormState (+29 more)

### Community 2 - "Domain _isProducteur"
Cohesion: 0.06
Nodes (34): ArgumentError, assignerArtisan, BuildingManager, Domain, _isProducteur, _metierFor, retirerArtisan, StateError (+26 more)

### Community 3 - "dart:math xp_config.dart"
Cohesion: 0.06
Nodes (30): dart:math, getXpForLevel, XPConfig, addAll, ArgumentError, Batiment, _collectIds, createBatiment (+22 more)

### Community 4 - "dart:async rarity_config.dart"
Cohesion: 0.07
Nodes (28): dart:async, baseFor, RarityConfig, DomainManager, getNovas, _indexOfDomain, _recruterPersonnage, StateError (+20 more)

### Community 5 - "mapping_screen.dart AlertDialog"
Cohesion: 0.06
Nodes (31): AlertDialog, build, _buildAssignSection, _buildDomainTile, _buildXpTestZone, Card, _CategorySection, Column (+23 more)

### Community 6 - "flutter 14/03/2026"
Cohesion: 0.08
Nodes (29): Android SDK : PARTIAL — ANDROID_SDK_ROOT/ANDROID_HOME non définis, Licences Android : NOT OK — action requise (yes | flutter doctor --android-licenses), installation_audit.md — Rapport d'installation Terra Nova (état machine du 14/03/2026), INSTALLATION_GUIDE.md — Guide d'installation système générique multi-OS, Procédure de vérification automatisée / génération de rapport (section F/G), Checklist missions complétée (production, rareté, modèles enrichis, LoopManager, UI test, suppression test obsolète), Cohérence globale validée : ProductionService/ResourceTransformManager, XPManager/XPConfig, LoopManager, UI Mapping/Dev, Commandes : flutter pub get, flutter analyze, flutter run -d chrome (+21 more)

### Community 7 - "Create Destroy"
Cohesion: 0.17
Nodes (16): Create(), Destroy(), EnableFullDpiSupportIfAvailable(), GetClientArea(), GetThisFromHandle(), GetWindowClass(), MessageHandler(), OnCreate() (+8 more)

### Community 8 - "./base_element.dart ./batiment.dart"
Cohesion: 0.12
Nodes (14): ./base_element.dart, ./batiment.dart, ../constants/rarity_config.dart, Artisan, isAssigned, baseProductionFromResource, Batiment, Domain (+6 more)

### Community 9 - "population_manager.dart ArgumentError"
Cohesion: 0.11
Nodes (18): ArgumentError, canAddArtisan, canAddToBuilding, canAddVillageois, _capacityForBuildingKeyLevel, countArtisans, countAssignedToBuildingByType, countVillageois (+10 more)

### Community 10 - "ressources_table.dart _artisanCountForResource"
Cohesion: 0.13
Nodes (14): _artisanCountForResource, build, cmp, cmpNum, Column, DataColumn, DataRow, exportJson (+6 more)

### Community 11 - "my_application.cc my_application_activate"
Cohesion: 0.22
Nodes (0): 

### Community 12 - "constantes.dart AppDimens"
Cohesion: 0.25
Nodes (7): AppDimens, AppIds, AppNames, AppStrings, AppTheme, BuildingKeys, ResourceKeys

### Community 13 - "préfixes lib/"
Cohesion: 0.25
Nodes (8): Corrections appliquées : AppIds centralisés, CreationService harmonisé, libellés Animaux centralisés via AppStrings, Divergences détectées : doc/code décalés, valeurs en dur non centralisées, préfixes IDs mixtes, XP hors courbe XPConfig, dev_init.json non utilisé, Fichiers modifiés : constantes.dart, creation_service.dart, data_init_service.dart, Méthodologie Terra Nova en 7 étapes (plan, scan, analyse, corrections, centralisation, vérification, rapport), plan.md — "TerraNova 1.1 — Mission d'audit complet et corrections", ~28 fichiers .dart dans lib/, Architecture lib/ (core: constants, managers, models, services, utils ; ui/screens), Source de vérité code : lib/core/constants/constantes.dart (AppIds, préfixes pers-/bat-/res-)

### Community 14 - "AppDelegate.swift AppDelegate"
Cohesion: 0.29
Nodes (2): AppDelegate, FlutterAppDelegate

### Community 15 - "main.dart build"
Cohesion: 0.33
Nodes (5): build, main, MaterialApp, TerraNovaApp, package:terranova/ui/screens/mapping/mapping_screen.dart

### Community 16 - "FlutterWindow MessageHandler"
Cohesion: 0.33
Nodes (1): FlutterWindow()

### Community 17 - "GeneratedPluginRegistrant.java GeneratedPluginRegistrant"
Cohesion: 0.4
Nodes (2): GeneratedPluginRegistrant, -registerWithRegistry

### Community 18 - "RunnerTests.swift RunnerTests"
Cohesion: 0.4
Nodes (2): RunnerTests, XCTestCase

### Community 19 - "handle_new_rx_page __lldb_init_module"
Cohesion: 0.5
Nodes (2): handle_new_rx_page(), Intercept NOTIFY_DEBUGGER_ABOUT_RX_PAGES and touch the pages.

### Community 20 - "xp_stats.dart copyWith"
Cohesion: 0.5
Nodes (3): copyWith, resetXp, XPStats

### Community 21 - "MainFlutterWindow.swift MainFlutterWindow"
Cohesion: 0.5
Nodes (2): MainFlutterWindow, NSWindow

### Community 22 - "CreateAndAttachConsole GetCommandLineArguments"
Cohesion: 0.67
Nodes (2): GetCommandLineArguments(), Utf8FromUtf16()

### Community 23 - "MainActivity.kt MainActivity"
Cohesion: 1.0
Nodes (1): MainActivity

### Community 24 - "base_element.dart BaseElement"
Cohesion: 1.0
Nodes (1): BaseElement

### Community 25 - "fl_register_plugins generated_plugin_registrant.cc"
Cohesion: 1.0
Nodes (0): 

### Community 26 - "main.cc main"
Cohesion: 1.0
Nodes (0): 

### Community 27 - "RegisterGeneratedPlugins GeneratedPluginRegistrant.swift"
Cohesion: 1.0
Nodes (0): 

### Community 28 - "RegisterPlugins generated_plugin_registrant.cc"
Cohesion: 1.0
Nodes (0): 

### Community 29 - "wWinMain main.cpp"
Cohesion: 1.0
Nodes (0): 

### Community 30 - "GeneratedPluginRegistrant.h"
Cohesion: 1.0
Nodes (0): 

### Community 31 - "Runner-Bridging-Header.h"
Cohesion: 1.0
Nodes (0): 

### Community 32 - "rarity.dart"
Cohesion: 1.0
Nodes (0): 

### Community 33 - "generated_plugin_registrant.h"
Cohesion: 1.0
Nodes (0): 

### Community 34 - "my_application.h"
Cohesion: 1.0
Nodes (0): 

### Community 35 - "generated_plugin_registrant.h"
Cohesion: 1.0
Nodes (0): 

### Community 36 - "resource.h"
Cohesion: 1.0
Nodes (0): 

### Community 37 - "utils.h"
Cohesion: 1.0
Nodes (0): 

### Community 38 - "win32_window.h"
Cohesion: 1.0
Nodes (0): 

## Ambiguous Edges - Review These
- `TerraNova (projet)` → `Aucune décision figée formellement actée avant l'audit du 2026-08-06`  [AMBIGUOUS]
  PROJET_CONTEXTE.md · relation: conceptually_related_to
- `README.md — boilerplate Flutter par défaut ("A new Flutter project")` → `WHY : accumulation de documents ponctuels (audits, rapports d'installation) non nettoyés après usage, dépassant la limite méthodologique de 5 fichiers .md`  [AMBIGUOUS]
  README.md · relation: rationale_for

## Knowledge Gaps
- **260 isolated node(s):** `MainActivity`, `Artisan`, `isAssigned`, `Intercept NOTIFY_DEBUGGER_ABOUT_RX_PAGES and touch the pages.`, `-registerWithRegistry` (+255 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **Thin community `MainActivity.kt MainActivity`** (2 nodes): `MainActivity.kt`, `MainActivity`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `base_element.dart BaseElement`** (2 nodes): `base_element.dart`, `BaseElement`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `fl_register_plugins generated_plugin_registrant.cc`** (2 nodes): `fl_register_plugins()`, `generated_plugin_registrant.cc`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `main.cc main`** (2 nodes): `main.cc`, `main()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `RegisterGeneratedPlugins GeneratedPluginRegistrant.swift`** (2 nodes): `RegisterGeneratedPlugins()`, `GeneratedPluginRegistrant.swift`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `RegisterPlugins generated_plugin_registrant.cc`** (2 nodes): `RegisterPlugins()`, `generated_plugin_registrant.cc`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `wWinMain main.cpp`** (2 nodes): `wWinMain()`, `main.cpp`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `GeneratedPluginRegistrant.h`** (1 nodes): `GeneratedPluginRegistrant.h`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Runner-Bridging-Header.h`** (1 nodes): `Runner-Bridging-Header.h`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `rarity.dart`** (1 nodes): `rarity.dart`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `generated_plugin_registrant.h`** (1 nodes): `generated_plugin_registrant.h`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `my_application.h`** (1 nodes): `my_application.h`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `generated_plugin_registrant.h`** (1 nodes): `generated_plugin_registrant.h`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `resource.h`** (1 nodes): `resource.h`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `utils.h`** (1 nodes): `utils.h`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `win32_window.h`** (1 nodes): `win32_window.h`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `TerraNova (projet)` and `Aucune décision figée formellement actée avant l'audit du 2026-08-06`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `README.md — boilerplate Flutter par défaut ("A new Flutter project")` and `WHY : accumulation de documents ponctuels (audits, rapports d'installation) non nettoyés après usage, dépassant la limite méthodologique de 5 fichiers .md`?**
  _Edge tagged AMBIGUOUS (relation: rationale_for) - confidence is low._
- **Why does `package:terranova/core/constants/constantes.dart` connect `Domain _isProducteur` to `build dispose`, `monnaie_service.dart addNovas`, `dart:math xp_config.dart`, `dart:async rarity_config.dart`, `mapping_screen.dart AlertDialog`, `population_manager.dart ArgumentError`, `ressources_table.dart _artisanCountForResource`, `main.dart build`?**
  _High betweenness centrality (0.103) - this node is a cross-community bridge._
- **Why does `package:terranova/core/models/xp/xp_stats.dart` connect `./base_element.dart ./batiment.dart` to `monnaie_service.dart addNovas`, `Domain _isProducteur`, `dart:math xp_config.dart`, `dart:async rarity_config.dart`, `mapping_screen.dart AlertDialog`?**
  _High betweenness centrality (0.101) - this node is a cross-community bridge._
- **Why does `package:terranova/core/models/domain.dart` connect `build dispose` to `monnaie_service.dart addNovas`, `Domain _isProducteur`, `mapping_screen.dart AlertDialog`, `population_manager.dart ArgumentError`, `ressources_table.dart _artisanCountForResource`?**
  _High betweenness centrality (0.076) - this node is a cross-community bridge._
- **What connects `MainActivity`, `Artisan`, `isAssigned` to the rest of the system?**
  _260 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `build dispose` be split into smaller, more focused modules?**
  _Cohesion score 0.04 - nodes in this community are weakly interconnected._