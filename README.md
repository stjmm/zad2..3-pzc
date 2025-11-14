# Zadanie 2.3: Budowanie aplikacji Python z Paketo Buildpacks

## Wymagania

Do zbudowania i uruchomienia projektu lokalnie potrzebne są:
* Docker
* Pack CLI

## 1. Krok 1: Przygotowanie aplikacji

1.  Kopiujemy repozytorium

## 2. Krok 2: Instrukcja budowania obrazu

Gdy masz juz w katalogu `app.py`, `requirements.txt`, `Procfile` i szablony, mozesz zbudowac obraz uruchamiajac:

```bash
pack build zadanie-2.3 --builder gcr.io/buildpacks/builder:v1
```

Aby uruchomic aplikacje
```bash
docker run --rm -it -p 8080:8080 --env PORT=8080 zadanie-2.3
```

## 3. Krok 3: Otworz aplikacje http://localhost:8080
