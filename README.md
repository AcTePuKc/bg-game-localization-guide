# Ръководство за превод на игри на български

[Отворете ръководството](https://actepukc.github.io/bg-game-localization-guide/)

Главите са отделни Markdown страници в `docs/`. Подредбата на менюто е в `mkdocs.yml`.

## Локален преглед под Windows

```powershell
py -m pip install -r requirements.txt
py -m mkdocs serve
```

Отворете `http://127.0.0.1:8000/`. За проверка на компилацията изпълнете `py -m mkdocs build --strict`.

GitHub Pages използва **GitHub Actions** като източник. Промените в `main` се публикуват от работния процес `Publish documentation`.
