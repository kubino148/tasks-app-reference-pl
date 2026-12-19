# Tasks app: dwa małe serwisy

API listy zadań, które wywołuje małą funkcję bez stanu do porządkowania tytułów zadań.

| Serwis | Folder | Port | Co robi |
|---|---|---|---|
| tasks-api | `services/tasks-api` | 5000 | CRUD dla zadań. Przy tworzeniu zadania wywołuje `title-normalizer`. |
| title-normalizer | `services/title-normalizer` | 5001 | Jedna funkcja: `POST /invoke` obcina tytuł, zwija spacje i zamienia pierwszą literę na wielką. |

Jeśli `title-normalizer` nie działa, `tasks-api` nadal tworzy zadanie z surowym tytułem i `"normalized": false`.

## Endpointy

tasks-api:

- `GET /health`
- `GET /tasks`
- `POST /tasks` z `{"title": "..."}`: 201, albo 400 dla pustego tytułu lub treści, która nie jest JSON-em
- `GET /tasks/<id>`: 200 lub 404
- `DELETE /tasks/<id>`: 204 lub 404

title-normalizer:

- `GET /health`
- `POST /invoke` z `{"title": "  buy   milk "}` zwraca `{"title": "Buy milk"}`; 400, jeśli `title` nie jest tekstem

## Uruchomienie (dwa terminale)

Każdy serwis ma własny plik `requirements.txt`.

```bash
# terminal 1
cd services/title-normalizer
pip install -r requirements.txt
flask --app app:create_app run --port 5001

# terminal 2
cd services/tasks-api
pip install -r requirements.txt
NORMALIZER_URL=http://localhost:5001 flask --app app:create_app run --port 5000
```

Wypróbuj:

```bash
curl -X POST localhost:5000/tasks -H 'Content-Type: application/json' -d '{"title": "  buy   milk "}'
curl localhost:5000/tasks
```

Zatrzymaj terminal 1 i utwórz kolejne zadanie: nadal działa, z `"normalized": false`.

## Testy

Uruchom w folderze każdego serwisu:

```bash
pytest
```

## Firewall w Codespaces

Jeśli kontenery nie mogą się ze sobą połączyć w twoim Codespace, uruchom to jednorazowo. Nowy Codespace wymaga tego od nowa. Druga linia powinna wypisać `-P FORWARD ACCEPT`:

```bash
sudo iptables-legacy -P FORWARD ACCEPT
sudo iptables-legacy -S FORWARD | head -1
```

## Co obejmuje każde spotkanie

Repo rośnie spotkanie po spotkaniu. Najpierw pipeline (`.github/workflows/ci.yml`), potem kontenery, infrastruktura i monitoring. Znajdź poniżej swoje spotkanie, żeby zobaczyć, czego dotyczy. Nic tutaj nie jest pracą domową, a późniejsze tematy są planowane: kolejność i szczegóły mogą się zmienić.

### Spotkanie 1: pierwszy CI

Workflow, który uruchamia się przy każdym pushu: pobiera kod, ustawia Pythona, instaluje zależności, uruchamia `pytest`.

Zadania: zepsuj test na branchu i przeczytaj czerwony przebieg. Znajdź, który krok się nie powiódł i dlaczego.

### Spotkanie 2: CI w szczegółach

Ten sam workflow dla obu serwisów i kilku wersji Pythona (macierz). Wynik testów jest zapisany jako artefakt. Skan bezpieczeństwa Bandit tworzy raport HTML, również zapisany jako artefakt. `continue-on-error` pozwala jobowi iść dalej, gdy Bandit coś znajdzie.

Zadania: przeczytaj części o macierzy i `upload-artifact` w [składni workflow](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax). Pobierz artefakt ze strony przebiegu i otwórz go.

### Spotkanie 3: CD z GitHub Pages

Job `deploy` czeka na `run_tests` (`needs`), pobiera dwa raporty Bandita, buduje `index.html` i publikuje całość przez GitHub Pages. Job `generate_api_docs` tworzy dokumentację API obu serwisów przez pdoc, a strona główna linkuje do niej. Deploy uruchamia się tylko po scaleniu pull requesta: trigger `pull_request` ma typy aktywności `opened`, `synchronize` i `closed`, a `deploy` sprawdza pole `merged`. Pages wymaga publicznego repo na darmowym koncie, a to, co publikujesz, jest publiczne.

Dwóch ustawień nie ma w pliku. Ustaw je we własnym repo:

- Settings > Pages > Source: GitHub Actions (repo musi być publiczne).
- Settings > Environments > github-pages > Deployment branches and tags: dodaj regułę `refs/pull/*/merge`. Bez niej job `deploy` scalonego pull requesta zostanie odrzucony z komunikatem: Branch "refs/pull/N/merge" is not allowed to deploy to github-pages due to environment protection rules.

Dokumentacja: [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages), [events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows).

Zadania:

1. Automatycznie generowana dokumentacja API: dodaj dowolne narzędzie dokumentujące kod Flaska, uruchom polecenie tworzące HTML, wgraj go, opublikuj na swojej stronie i podlinkuj ze strony głównej. Nie zmieniaj `services/`. [pdoc](https://pdoc.dev/) to jedna z łatwych opcji.
2. Deploy tylko po scaleniu pull requesta (sprawdź typy aktywności `pull_request` i pole `merged`).
3. Przeczytaj cały swój `ci.yml` i wyjaśnij sobie każdy job.

### Spotkanie 4: obrazy i kontenery Dockera

Dockerfile opisuje obraz: obraz bazowy plus kroki, które dodają twój serwis. Budujesz obraz, uruchamiasz go jako kontener i docierasz do niego przez port.

Dokumentacja: [Dockerfile reference](https://docs.docker.com/reference/dockerfile/), [Building best practices](https://docs.docker.com/build/building/best-practices/), [Forwarding ports in your codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/forwarding-ports-in-your-codespace).

Zadania:

1. Dockerfile dla `tasks-api`: zbuduj obraz, uruchom go, potem `curl` na `/health` i `POST /tasks`. Nie zmieniaj `services/`.
2. To samo dla `title-normalizer`.
3. Plik `.dockerignore` dla każdego serwisu.
4. Uruchom kontener jako użytkownik, który nie jest rootem.

### Spotkanie 5: Docker Compose i publikowanie obrazów

Plik `compose.yaml` opisuje kilka serwisów i uruchamia je jednym poleceniem. Nazwa każdego serwisu jest nazwą hosta w sieci, którą tworzy Compose. Job `build_images` buduje oba obrazy przy każdym przebiegu, a job może opublikować obraz w rejestrze (`ghcr.io`) tokenem przebiegu.

W Codespace ruch między kontenerami w sieci Compose jest domyślnie odrzucany: polecenie jest w sekcji „Firewall w Codespaces” i działa tylko w tym Codespace.

Dokumentacja: [Compose file reference](https://docs.docker.com/reference/compose-file/), [Services: healthcheck and depends_on](https://docs.docker.com/reference/compose-file/services/), [docker compose up](https://docs.docker.com/reference/cli/docker/compose/up/), [Interpolation and the .env file](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/), [Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).

Zadania:

1. Job `build_images` w `.github/workflows/ci.yml`: macierz po `tasks-api` i `title-normalizer`, `docker build` dla każdego z jego folderu. Tylko buduje. Jego przebieg na `main` jest zielony.
2. Plik `compose.yaml` w katalogu głównym repo: oba serwisy, każdy budowany ze swojego folderu, opublikowane porty 5000 i 5001. `docker compose up --build` uruchamia oba.
3. `tasks-api` dociera do `title-normalizer` po nazwie serwisu. `POST /tasks` z tytułem `  buy   MILK ` zwraca `"title":"Buy MILK"` i `"normalized":true`. Błędny wynik jest cichy: zadanie powstaje, a `normalized` ma wartość `false`.
4. Job `publish_images` w `ci.yml`: działa tylko przy pushu, nie przy pull requeście, po `build_images`. Dla obu serwisów wgrywa obraz do `ghcr.io/<owner>/<service>`, otagowany SHA commita. Przez pull request: po scaleniu przebieg na `main` publikuje. Znajdź paczkę. Strona Working with the Container registry pokazuje logowanie, build i push.
5. Healthcheck dla `title-normalizer`, a `tasks-api` startuje dopiero, gdy `title-normalizer` jest zdrowy. `docker compose ps` pokazuje `healthy`.
6. Job `smoke_test` w `ci.yml`: uruchom oba serwisy przez Compose, utwórz zadanie przez `POST /tasks`, zakończ job błędem, gdy `normalized` nie jest `true`, zatrzymaj serwisy.
7. Przenieś dwa opublikowane porty i wartość `NORMALIZER_URL` z `compose.yaml` do pliku `.env`. `docker compose config` pokazuje ten sam wynik co wcześniej.

### Spotkanie 6: ochrona main i skanowanie obrazów

Ruleset na `main` może wymagać pull requestów, akceptacji i nazwanych checków oraz mieć listę bypass. Job skanujący sprawdza obraz w bazie znanych podatności i może zakończyć przebieg błędem; publikacja może na niego czekać. Akcję można przypiąć przez commit.

Rulesetu nie ma w pliku. Ustaw go we własnym repo (Settings > Rules > Rulesets, New branch ruleset): dowolna nazwa, Enforcement status Active, cel: domyślny branch, lista bypass: Repository admin z Always allow, wymagany pull request z 1 akceptacją, wymagane checki `run_tests (tasks-api, 3.12)`, `run_tests (title-normalizer, 3.12)`, `build_images (tasks-api)` i `build_images (title-normalizer)`. Po pierwszym zielonym skanie dodaj `scan_images (tasks-api)` i `scan_images (title-normalizer)`. Enforcement status Disabled wyłącza ruleset. Ruleset wymaga publicznego repo na darmowym koncie. Repo utworzone z szablonu nie ma ustawień Pages: bez dwóch ustawień ze Spotkania 3 job `deploy` po scaleniu pull requesta jest czerwony.

Dokumentacja: [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets), [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks), [Trivy Action README](https://github.com/aquasecurity/trivy-action#readme), [Trivy: container image](https://trivy.dev/docs/latest/guide/target/container_image/), [Trivy: filtering](https://trivy.dev/docs/latest/guide/configuration/filtering/).

Zadania:

1. Ruleset na `main` z ustawieniami powyżej. Otwórz pull request z dowolną zmianą, przeczytaj pole scalania i scal go przez bypass.
2. Job `scan_images` po `build_images`: macierz po obu serwisach, skan Trivy każdego obrazu; skan kończy przebieg błędem, gdy znajdzie `CRITICAL` lub `HIGH` z dostępną poprawką (albo tylko `CRITICAL`, jeśli skan z `HIGH` jest czerwony). Akcja Trivy przypięta przez SHA commita wydania, które sprawdzisz. `publish_images` działa dopiero po `scan_images`. Zrób to w pull requeście, dodaj dwa checki `scan_images` do rulesetu, potem scal.
3. Job `checks_passed`, który potrzebuje `run_tests`, `build_images` i `scan_images` i kończy się błędem, jeśli któryś z nich się nie powiódł. Wymagaj tej jednej nazwy w rulesecie.
4. Przypnij pozostałe akcje w `ci.yml` przez pełny SHA commita, z wersją w komentarzu.
5. Przeczytaj cały swój `ci.yml` i powiedz na głos, co robi każdy job.

### Plany na później

- Porządek w zależnościach i repo: Dependabot, obraz bazowy przypięty po digeście, `CODEOWNERS`, szablon pull requesta, liniowa historia. Dokumentacja: [Dependabot options reference](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference), [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).
- Historia gita: branche, cherry-pick, squash merge i rebase. Dokumentacja: [Git Branching - Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing).
- Monitoring: metryki z aplikacji, Prometheus, Grafana. Dokumentacja: [Prometheus overview](https://prometheus.io/docs/introduction/overview/).
