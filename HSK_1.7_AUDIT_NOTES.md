# Заметки аудита совместимости с HSK 1.7 (некритичные находки)

Этот файл содержит некритичные дубли и наблюдения, найденные при аудите **HSK more content** и **HMC bizarre materials** под RimWorld 1.7 + HSK 1.7 (`alpha`). Они **не вызывают падений и ошибок в логе**, поэтому не изменялись в основном PR совместимости, чтобы не затрагивать структуру и баланс мода без согласования с автором.

---

## 1. Три дубля дефов с `Core_SK`

### 1.1. `SlingBall.xml` (снаряды для пращи)
- **Файлы:**
  - `HSK more content/Defs/CombatExtended/Ammo/Neolithic/SlingBall.xml`
  - `Core_SK/Defs/CombatExtended/Ammo/Neolithic/SlingBall.xml`
- **Суть:** файл в HMC полностью повторяет 8 `defName` из `Core_SK` (`AmmoSlingBalls`, `AmmoSet_SlingBall`, `Ammo_SlingBall_Stone`, `Ammo_SlingBall_Metallic`, `Projectile_SlingBall_Stone`, `Projectile_SlingBall_Metallic`, `MakeAmmo_SlingBall_Stone`, `MakeAmmo_SlingBall_Metallic`), из-за чего они регистрируются в игре дважды.
- **Фактические отличия HMC от `Core_SK` (4 строки):**
  - `ammoClass`: `StoneSlingBall_HMC` / `MetallicSlingBall_HMC` вместо `StoneSlingBall` / `MetallicSlingBall`;
  - `MakeAmmo_SlingBall_Metallic`: верстак `CraftingSpot` (вместо `FueledSmithy` / `WeaponCraftingWorkTable`) и исследование `Craft_0` (вместо `Craft_B1`).
- **Рекомендация:** удалить дубликат из `Defs/` и перенести эти 4 отличия в небольшой XPath-патч в `Patches/`.

### 1.2. `Gun_ZeonBlaster` (пушка механоида Zeon)
- **Файлы:**
  - `HSK more content/Defs/ThingDefs_Weapons/Weapons_Mechanoid.xml` (строка ~151)
  - `Core_SK/Defs/ThingDefs_Weapons/Weapons_Mechanoid.xml` (строка ~328)
- **Суть:** оба мода объявляют `<ThingDef>` с одинаковым `defName` `Gun_ZeonBlaster` и одинаковым тегом `ZEON`:
  - `Core_SK`: *Zeon Blaster*, патроны `AmmoSet_6x24mmCharged` / `Bullet_6x24mmCharged`, очередь 30, `SightsEfficiency 1.1`, `ShotSpread 0.15`, звук `ShotPlasma`.
  - `HMC`: *Blaster Unc-B71 Zeon*, патроны `AmmoSet_BlasterBoltZeon` / `Bullet_BlasterZeon`, очередь 25, `SightsEfficiency 1.5`, `ShotSpread 0.11`, звук `ShotM98Widow`.
- **Рекомендация:** если задача — глобально переделать Zeon Blaster из `Core_SK`, оформить изменения через `PatchOperationReplace` в `Patches/` вместо второго `<ThingDef>` в `Defs/`.

### 1.3. `Antlers` (группа частей тела)
- **Файл:** `HSK more content/Defs/Bodies/BodyPartGroups_Jackalope.xml`
- **Суть:** 5 строк (`<defName>Antlers</defName>`, `<label>antlers</label>`) — 100% идентичная копия уже существующего в `Core_SK` `BodyPartGroupDef`.
- **Рекомендация:** файл можно безопасно удалить.

---

## 2. Прочие некритичные наблюдения (опционально)

- **Дубликат рецепта `MakeAmmo_15x65mmCharged_Buck`** (`Patches/CombatExtended/Ammo/Advanced/15x65mmDiffusingCharged.xml:139–191`): в `Core_SK` уже создаётся `MakeAmmo_15x65mmDiffusingCharged_Buck` на 80 патронов, а HMC добавляет второй рецепт `MakeAmmo_15x65mmCharged_Buck` на 60 того же патрона. Если партия в 60 шт. намеренная — лучше патчить существующий рецепт из `Core_SK`.
- **Тег `Apparel_Ushanka` в `Biotech/Patches/PawnKindDefs_Humanlikes/HMC_Pawn_Patch.xml`** (12 вхождений в `<apparelTags>`): `Apparel_Ushanka` — это `defName`, а не тег (0 провайдеров). Актуальная шапка `Hat_Ushanka` уже имеет соседний тег `CryptosleepSpacer`; мёртвый тег можно убрать (или перенести `Hat_Ushanka` в `apparelRequired`, если шапка обязательна).
- **Опциональный Parabellum (`Defs/CombatExtended/Ammo/Pistols/MicroTurretAmmoSet.xml:79–83`)**: в `AmmoSet_MicroTurretAMR_HMC` продублированы `Ammo_TuF_AP` и `Ammo_TuF_APHE`, а `Ammo_8mmM_KP` в строке 79 ссылается на `Bullet_8x94mmPzB_AP` (в строке 58 — на `Bullet_8mmM_KP`).
- **Перезапись двумя более поздними модами сборки**:
  - `Patches/Meals/RecipeDefs_Meals.xml` добавляет `ExoticMisc` для `Honey`, но `Core_SK_ModsModule/Patches/MiscBeesAndHoney/MeadAndHoneyPatch.xml` позже перезаписывает `tradeTags` целиком;
  - `Patches/TradersPatch.xml` добавляет `Fungicine` в `Base_Neolithic_Standard`, но `HSKMoreBalanceEconomy/Patches/Core_SK/Base_NeolithicStockFix.xml` позже перезаписывает весь список товаров.
- **Мелкие дубли и осиротевшие ключи в русском переводе (`Languages/Russian/DefInjected/`)**:
  - `ThingDefs/Ammo_SK_HMC.xml:91–107` — 4 дубля ключей `Ammo_473x33mmCaseless_*.label`;
  - `ThingDefs/Races_Animals_HMC.xml:24–25` — дубль `HMC_beaver.label` / `.description` из `Races_Animal_MiscGroup.xml`;
  - `IncidentDef/Incidents_Map_Misc.xml:4–6` и `ThingDefs/Weapons_Guns_HMC.xml:9–10` — ключи от отсутствующих `Sharknado` / `SharknadoGenerator`.
- **`About/About.xml`**: `skyarkhangel.HSK` и `CETeam.CombatExtended` указаны в `<loadAfter>`, но не в `<modDependencies>`.
