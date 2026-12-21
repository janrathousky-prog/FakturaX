# FakturaX

Fakturační program pro malé podnikatele (OSVČ): faktury, zálohy, dobropisy, nabídky, odběratelé, upomínky, export ISDOC a zálohy dat. Volitelné moduly, např. **Autoservis** (zakázkové listy, vozidla).

Program běží lokálně na vašem počítači, data zůstávají u vás.

## Stažení a instalace (Windows)

1. Stáhněte nejnovější `FakturaX-Setup-<verze>.exe` z [Releases](https://github.com/janrathousky-prog/FakturaX/releases/latest).
2. Ověřte pravost (PowerShell) a porovnejte s obsahem souboru `.sha256` u vydání:
   ```powershell
   Get-FileHash .\FakturaX-Setup-<verze>.exe -Algorithm SHA256
   ```
3. Instalátor zatím není podepsaný certifikátem, Windows proto ukáže SmartScreen: **Další informace › Přesto spustit**.

## Aktualizace

Program si jednou denně zkontroluje tuto stránku vydání (vypnout jde v Nastavení › Program). Když je nová verze, ukáže upozornění a aktualizuje se jedním tlačítkem.

Každé vydání je podepsané klíčem Ed25519. Program před instalací ověří podpis i SHA-256 staženého souboru a nepodepsanou nebo změněnou aktualizaci odmítne. Veřejný klíč:

```
WX+jcj21CHwCqBk2Oahpv7CvuRjpqtd0pR5FUfUBGVw=
```

## Zdrojový kód

Zdrojový kód bude zveřejněn v tomto repozitáři po dokončení bezpečnostního auditu. Program vzniká s otevřeně přiznaným využitím AI nástrojů.

## Licence

[EUPL-1.2](LICENSE)
