# devops-ci-app

Учебное Flask-приложение для практической работы № 10.
CI: Pylint → pytest → Docker build → smoke-test → GHCR.
Публикация образа выполняется только из `main`. В Pull Request выполняются 
проверки без push.
- health endpoint: `/health`;
- образ: `ghcr.io/burugaz/devops-ci-app`;
- основной workflow: `.github/workflows/ci.yml`.

## Проверка сохранённого образа

Если GHCR отклоняет публикацию после успешной проверки контейнера, в Artifacts запуска на main сохраняется архив на семь дней. Отказ остаётся видимым в статусе image, автоматический деплой не выполняется. После скачивания и распаковки артефакта проверьте контрольную сумму и импортируйте образ.

```bash
sha256sum -c image.tar.gz.sha256
docker load -i image.tar.gz
```

Команда загрузки выведет полное имя с SHA. Для запуска укажите его в переменной IMAGE и выполните `docker run --rm -p 127.0.0.1:5000:5000 "$IMAGE"`. В другом терминале проверьте `curl -fsS http://127.0.0.1:5000/health`.
