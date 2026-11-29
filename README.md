<p align="center">
  <img src="src/main/resources/assets/autovault/icon.png" width="96" alt="AutoVault">
</p>

<h1 align="center">AutoVault</h1>

<p align="center">
  Client-side Fabric mod that automatically opens Trial Chamber Vaults and filters loot by your whitelist.
</p>

<p align="center">
  <a href="https://github.com/Fix85/AutoVault/actions/workflows/build.yml"><img src="https://github.com/Fix85/AutoVault/actions/workflows/build.yml/badge.svg?branch=mc-1.21.11" alt="build"></a>
  <a href="https://github.com/Fix85/AutoVault/releases/latest"><img src="https://img.shields.io/github/v/release/Fix85/AutoVault?label=release" alt="release"></a>
  <img src="https://img.shields.io/badge/minecraft-1.21.11-62b47a" alt="Minecraft 1.21.11">
  <img src="https://img.shields.io/badge/loader-fabric-dbd0b4" alt="Fabric">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="license">
</p>

<p align="center">
  <a href="#english">English</a> · <a href="#%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9">Русский</a> · <a href="#supported-versions">Versions</a>
</p>

---

> **Branch `mc-1.21.11`** targets **Minecraft 1.21.11** with **Fabric Loader 0.19.2**, **Fabric API 0.141.3+1.21.11**, and **Java 21** (Yarn mappings).

## Supported Versions

| Minecraft | Branch | Java | Mappings |
|---|---|---|---|
| **26.3** | [`mc-26.3`](https://github.com/Fix85/AutoVault/tree/mc-26.3) | 25 | Mojang |
| **26.2** | [`mc-26.2`](https://github.com/Fix85/AutoVault/tree/mc-26.2) | 25 | Mojang |
| **26.1.2** | [`mc-26.1`](https://github.com/Fix85/AutoVault/tree/mc-26.1) | 25 | Mojang |
| **1.21.11** | [`mc-1.21.11`](https://github.com/Fix85/AutoVault/tree/mc-1.21.11) | 21 | Yarn |
| **1.21.8** | [`mc-1.21.8`](https://github.com/Fix85/AutoVault/tree/mc-1.21.8) | 21 | Yarn |
| **1.21.4** | [`mc-1.21.4`](https://github.com/Fix85/AutoVault/tree/mc-1.21.4) | 21 | Yarn |
| **1.21.1** | [`mc-1.21.1`](https://github.com/Fix85/AutoVault/tree/mc-1.21.1) | 21 | Yarn |
| **1.21** | [`mc-1.21`](https://github.com/Fix85/AutoVault/tree/mc-1.21) | 21 | Yarn |

---

## English

AutoVault watches the Trial Chamber Vault under your crosshair, displays the currently spinning reward above your hotbar, and uses the matching Trial Key automatically when the reward matches your whitelist.

### Features

- **Cursor Targeting:** Detects the Vault block under your crosshair using standard client block reach.
- **Smart Key Matching:** Selects a normal `Trial Key` or `Ominous Trial Key` based on the Vault type.
- **Live Item Preview:** Shows the currently spinning item name in the action bar above your hotbar.
- **Item Whitelist:** Only opens the Vault when the displayed item is enabled in your filter.
- **Wind Burst Check:** Optionally verifies that an Enchanted Book carries the `Wind Burst` enchantment before opening.
- **In-Game Config GUI:** Toggle vault types, quick presets, and custom item IDs without editing JSON by hand.

### Controls

| Key | Action |
|---|---|
| `G` | Toggle AutoVault on or off |
| `K` | Open the configuration screen |

### Configuration

Settings are stored in `.minecraft/config/autovault.json`:

| Option | Description |
|---|---|
| **Open Ominous Vaults** | Enable automatic opening of ominous vaults |
| **Open Normal Vaults** | Enable automatic opening of normal vaults |
| **Item Filter** | Toggle whitelist matching before using a key |
| **Item Presets** | Quick toggles for `Trident`, `Mace`, `Heavy Core`, and `Enchanted Book` |
| **Add / Remove** | Register any custom item ID (for example `minecraft:diamond`) |

---

## Русский

Клиентский Fabric-мод для Minecraft, который отслеживает Хранилище (Vault) под прицелом, показывает текущий крутящийся предмет над хотбаром и автоматически открывает сейф подходящим ключом, если предмет входит в ваш белый список.

### Возможности

- **Наведение по курсору:** Определяет конкретный блок Хранилища под прицелом на стандартной дистанции взаимодействия.
- **Подбор ключа:** Автоматически использует обычный `Ключ испытаний` или `Зловещий ключ испытаний` в зависимости от типа сейфа.
- **Превью награды:** Выводит название крутящегося предмета в строку над хотбаром (action bar) в реальном времени.
- **Фильтрация предметов:** Тратит ключ только тогда, когда отображаемый предмет разрешен в белом списке.
- **Проверка Wind Burst:** Для Зачарованных книг может проверять наличие именно чар `Wind Burst` перед открытием.
- **Игровое меню:** Удобное управление типами хранилищ, пресетами и пользовательскими ID предметов без правки JSON вручную.

### Управление

| Клавиша | Действие |
|---|---|
| `G` | Включить или выключить AutoVault |
| `K` | Открыть экран настроек |

### Настройка

Конфигурация сохраняется в `.minecraft/config/autovault.json`:

| Параметр | Описание |
|---|---|
| **Open Ominous Vaults** | Автооткрытие зловещих хранилищ |
| **Open Normal Vaults** | Автооткрытие обычных хранилищ |
| **Item Filter** | Проверка белого списка перед использованием ключа |
| **Item Presets** | Быстрые чекбоксы для `minecraft:trident`, `minecraft:mace`, `minecraft:heavy_core`, `minecraft:enchanted_book` |
| **Add / Remove** | Поле добавления любого ID предмета (например `minecraft:diamond`) |
