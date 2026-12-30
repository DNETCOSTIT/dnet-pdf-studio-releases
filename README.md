# DNET PDF Studio — wydania / releases

Publiczny punkt dystrybucji **DNET PDF Studio** — komercyjnego edytora PDF
i kreatora dokumentów (produkt ekosystemu [DNET-TECH](https://dnet-tech.pl)).

> Kod źródłowy aplikacji pozostaje prywatny. To repozytorium zawiera wyłącznie
> gotowe instalatory i metadane auto-aktualizacji.

## Pobierz najnowszą wersję

➡️ **[Najnowsze wydanie](https://github.com/DNETCOSTIT/dnet-pdf-studio-releases/releases/latest)**

- `DNET-PDF-Studio-Setup.exe` — instalator dla Windows 10/11 (64-bit)
- `DNET-PDF-Studio_*_aarch64.dmg` — wersja dla Maca z układem Apple (M1 lub nowszy), macOS 12 lub nowszy
- `latest.json`, `*_x64-setup.exe`, `*.sig` — pliki wbudowanego auto-updatera (Tauri)

## Status

🧪 **Beta** — wydania testowe. Okres próbny trwa 14 dni od pierwszego uruchomienia;
po nim podgląd i druk działają dalej, a zapis wymaga licencji.

Programy nie mają jeszcze płatnego podpisu wydawcy, więc system ostrzeże przy
pierwszym uruchomieniu:

- **Windows** („Nieznany wydawca”): **Więcej informacji → Uruchom mimo to**.
- **Mac**: spróbuj otworzyć program, a potem **Ustawienia systemowe → Prywatność
  i ochrona → Otwórz mimo to**.

Wcześniej możesz porównać sumę SHA-256 pliku z sumą w opisie wydania.

## Auto-aktualizacje

Wersja dla Windows sprawdza aktualizacje przez to repozytorium (Preferencje → O programie
→ Sprawdź aktualizacje). Aktualizacje są podpisane kluczem Ed25519 (niezależnie
od certyfikatu SmartScreen).

## Kontakt

📧 kontakt@dnet-tech.pl · 🌐 [dnet-tech.pl](https://dnet-tech.pl)

DNET TECHNOLOGIES sp. z o.o. · KRS 0001282960 · NIP 7394043436
