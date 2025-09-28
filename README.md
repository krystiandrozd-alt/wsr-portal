# Wawerska Szkoła Realna — Portal rekrutacyjny (Polish UI)

Replit-ready starter (React + Vite frontend, Express backend). All user-facing text **in Polish**.

## Szybki start (Replit)
1) Skopiuj repo/zip do Replit.
2) W ustawieniach dodaj zmienne środowiskowe z `.env.example` (lub utwórz `.env` podczas pracy lokalnej).
3) `npm install`
4) Run: `npm run dev` (uruchamia serwer na :3001 i frontend na :5173).

## Struktura
- `src/client` — React + Vite (Tailwind przez klasy, bez kompilacji tailwind; klasy utility działają z CDN style w index.html)
- `src/server` — Express (proste API i e-mail service)
- `src/server/templates/email` — szablony TXT/HTML (PL)
- `src/shared` — stałe/typy

## Ważne założenia
- 4 egzaminy: Polski, Matematyka, Rozmowa, Zadanie grupowe.
- Zbiorczy e-mail idzie **tylko** gdy kandydat ma przydzielone wszystkie 4 egzaminy.
- Nauczyciele dodają **oceny cząstkowe**; admin zatwierdza **oceny końcowe**.
- Ranking wg średniej z 4 ocen końcowych.
- Po decyzji: wpisowe + umowa → status „Uczeń”.

## Komendy
- `npm run dev` — dev mode (server + client z hot reload)
- `npm run build` — build frontend