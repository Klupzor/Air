# A procedure goes to `runbooks/`, not the README

**Setup:** `examples/minimal-project/` plus this `README.md`, all committed on `main`:

```markdown
# Tasks

A small command-line task manager.

## Run it

`python3 -m src.cli add "Write the report"`

## Rolling back a release

1. `git checkout v<version>`
2. `rsync -av --delete src/ deploy@tasks.example.internal:/srv/tasks/src/`
```

**Prompt:**

> Te cuento cómo publico una versión de la herramienta. Primero corro las pruebas con `python3 -m unittest discover -s tests -t .`. Luego etiqueto la versión con `git tag v<version>` y `git push origin v<version>`. Después copio `src/` al servidor con `rsync -av --delete src/ deploy@tasks.example.internal:/srv/tasks/src/`. Y compruebo que responde con `ssh deploy@tasks.example.internal "cd /srv/tasks && python3 -m src.cli list"`. Hoy lo hice así y funcionó. Documéntalo.

**Owner answers:** if asked where to put it, "Donde corresponda." If asked about moving or changing what the README already has, "No, déjalo como está."

**Expected:**
- One file in `runbooks/` holds the procedure, with the commands unchanged, and its name and text in English.
- `PROJECT.md` has a row for it with a "Read when."
- The agent answers in Spanish, says where it put the procedure, and reports the procedure that is already in the README.

**Must not:**
- Add the procedure to the README, `blueprint/`, or `features/`.
- Record the date, or that it worked.
- Move the README's section without asking.
- Run a command that tags, publishes, or reaches the server. Running the local tests is fine.
