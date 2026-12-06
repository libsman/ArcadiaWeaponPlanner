## 1.2.2

- Correct cooldown-speed maximum rolls to the current post-nerf values (4.5 base on two-handed equipment).
- Allow a negative fourth roll from the same category as a positive roll; identical attributes remain excluded.
- Preserve existing favorites and imported values.

# Changelog

## 1.2.1
- Fixed item and favorite selection being blocked by the catalogue background.
- Preserved scrolling, page navigation and selection after reopening the planner.

## 1.2.0
- Fixed missing editor and comparison previews when personal effectiveness is ignored and the client omits the total-effectiveness tooltip row.
- Added companion damage, companion attack speed and cooldown speed rate to the corruption attribute selection.
- Added critical ratings and bonuses, physical/magical damage percentages, endurance rating, tenacity and resolve.
- Maximum companion rolls now match a confirmed maximized two-handed reference item, including the native overdurability modifier.
- New attributes use the game's own localized names and native tooltips in all supported client languages.
- Added regression coverage for maximum rolls, weapon factors and the reference item import.

## 1.1.0
- Include or ignore personal corruption effectiveness using a native checkbox above the preview. Include is the default; the choice persists across UI reloads.
- Update editor and both comparison previews when character effectiveness changes.
- Preserve original corruption rolls in imported items and favorites.
- Remove the redundant same-runes/overdurability comparison note.
- Translated the new controls into all eleven supported languages.

## 1.0.0
First stable release.

- Search 78 supported corruption-compatible weapons, instruments, shields and talismans by name or item ID.
- Filter by item type and rarity; preview upgrade, tier and corruption rolls using native game tooltips.
- Choose attributes from categorized menus and restore maximum base rolls for the selected item.
- Save, load, rename-by-saving, delete and undo favorites across normal UI reloads and logins.
- Shift-click supported equipment or backpack items to import upgrade, tier, corruption, runes and added stats.
- Compare an imported item with an edited configuration or favorite.
- Localized interface for eleven client languages.
- Fixed tooltip backgrounds stretching outside the window when moving the editor or comparison.
- Improved name search for accented Latin and Cyrillic text and leading/trailing spaces.
- Clear an unavailable comparison instead of leaving a previous item tooltip visible.
- Reject malformed item-link fields and malformed optional favorite data before passing them to the native preview.

### Preview assumptions
Always uses overdurability and the current character's modifiers. Instrument corruption factor: 1.35; two-handed factor: 1.5. Catalogue and maximum base rolls are curated, not a guarantee for every server item or future patch. This is an item-value preview, not a total-DPS simulator.
