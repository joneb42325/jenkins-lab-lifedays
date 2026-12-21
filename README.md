# LifeDays — навчальний CI/CD та звіт з лабораторної роботи

Навчальний вебзастосунок на **Python (Flask, Gunicorn, Nginx)** із багатонодовим пайплайном **Jenkins** (Controller, Agent, Deploy Server). У фактичному середовищі на вузлах використовувався **Python 3.14** (у `venv` з пакетами з `requirements*.txt`) та **nginx/1.28.3**.

---

## Локальний запуск і тести

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/python -m pytest -q
.venv/bin/python -m flask --app app run --host 0.0.0.0
```

**Обмеження та примітки:**
* Серверу деплою потрібен доступ до PyPI (за потреби — під час підготовки середовища/залежностей).
* У тестах не використовувати реальні дати народження.
* Діапазони залежностей у `requirements*.txt` — навчальні, не lockfile для відтворюваного продакшну.

---

## Фактична інфраструктура лабораторної (VirtualBox)

У посібнику до архіву описано сценарій із чотирма ВМ, `linux-python`, `deploy-ssh` та адресою `192.168.56.104`. У фактичному прогоні використано таку схему:

| Роль | Hostname | IP-адреса (DHCP) | Служба Jenkins | Призначення |
| :--- | :--- | :--- | :--- | :--- |
| **Controller** | `jenkins-master` | `192.168.1.168` | `active` (`:8080`) | Вебінтерфейс, Credentials (`ssh-vladyslav-agent`), запуск пайплайнів |
| **Agent** | `jenkins-agent` | `192.168.1.157` | `inactive` | Виконання збірки (`label: jenkins-agent`, Linux amd64, OpenJDK 21) |
| **Deploy Server** | `deploy-server` | `192.168.1.135` | `inactive` | Прийом релізів у `/opt/app` (власник `vladyslav:vladyslav`), Gunicorn + Nginx |

---

## Покрокова реалізація

1. **Мережа та клонування ВМ:** після клонування усунуто дублювання hostname і конфлікти IP (`jenkins-master` під час сесії змінював адресу між `192.168.1.137` та `192.168.1.168`, для `deploy-server` оновлено MAC-адресу та отримано `192.168.1.135`). На вузлах агента й деплою вимкнено локальний `jenkins.service`.
2. **SSH та Credentials:** налаштовано безпарольний доступ по `ed25519` з `jenkins-master` на `jenkins-agent` і `deploy-server`, у Jenkins додано `ssh-vladyslav-agent`.
3. **Перевірка агента (`check-agent`):** пайплайн з `agent { label 'jenkins-agent' }` перевірив `hostname`, `id`, `java -version` (`SUCCESS`).
4. **Пайплайн деплою (`deploy-test`):** оскільки плагін `sshagent` відсутній, використано `withCredentials` + `sshUserPrivateKey` з `scp`/`ssh` у `/opt/app/app.txt` (`SUCCESS`).
5. **Підготовка середовища та SCM:** репозиторій з `Jenkinsfile`, `scripts/deploy.sh`, `config/lifedays.service` і `config/nginx.conf` опубліковано в гілці `main` ([joneb42325/jenkins-lab-lifedays](https://github.com/joneb42325/jenkins-lab-lifedays), з `.gitattributes` для LF). На `jenkins-agent` встановлено `python3-venv` / `python3.14-venv`. На `deploy-server` установлено та увімкнено `lifedays.service` (`/etc/systemd/system/lifedays.service`, `127.0.0.1:8000`), а Nginx переключено з `default` на `config/nginx.conf` (`/etc/nginx/sites-enabled/lifedays`).
6. **Повний пайплайн `lifedays-pipeline`:** `Test` (`pytest` — 11 passed) → `Package` → `Deploy` (`scripts/deploy.sh` розгортає реліз у `/opt/app/releases/<N>`, оновлює симлінк `/opt/app/current`, перезапускає `lifedays.service` через `sudo -n` і перевіряє `http://127.0.0.1/health`). Під час прогону усунуто дві типові проблеми: `curl 404` через активний дефолтний конфіг Nginx та `tar: .: file changed as we read it` (архів винесено за межі `.` у `../${BUILD_NUMBER}.tar.gz` із очищенням у `post { always }`).

---

## Перевірка розгортання

```bash
systemctl is-active lifedays.service
curl -i http://127.0.0.1/health
curl -sS -o /dev/null -w "HTTP %{http_code}\n" http://127.0.0.1/
```

**Фактичний результат перевірки на `deploy-server`:**
* `lifedays.service`: `active`
* `GET http://127.0.0.1/health`: `HTTP/1.1 200 OK`, `{"status":"ok","version":"1.0.0"}` (`nginx/1.28.3`)
* `GET http://127.0.0.1/`: `HTTP 200`

---

## Скріншоти

* `docs/screenshots/01-nodes-online.png` — стан вузлів у Jenkins (`jenkins-agent` онлайн).
* `docs/screenshots/02-check-agent.png` — успішний запуск `check-agent`.
* `docs/screenshots/03-master-and-deploy-ip.png` — перевірка мережі та hostname вузлів.
* `docs/screenshots/04-deploy-test-success.png` — лог `deploy-test` і вміст `/opt/app/app.txt`.
* `docs/screenshots/05-lifedays-pipeline-success.png` — успішний прогін `lifedays-pipeline` (`Test`, `Package`, `Deploy`).
* `docs/screenshots/06-deploy-server-health.png` — статус `lifedays.service` та відповіді `/health` і `/` через Nginx.
