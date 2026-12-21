# \# LifeDays — навчальний CI/CD та звіт з лабораторної роботи

# 

# Навчальний вебзастосунок на \*\*Python 3.12, Flask, Gunicorn, Nginx\*\* із багатонодовим пайплайном \*\*Jenkins\*\* (Controller, Agent, Deploy Server).

# 

# \## Локальний запуск і тести

# 

# ```bash

# python3 -m venv .venv

# .venv/bin/pip install -r requirements-dev.txt

# .venv/bin/python -m pytest -q

# .venv/bin/python -m flask --app app run --host 0.0.0.0

# ```

# 

# Обмеження та примітки:

# \- Серверу деплою потрібен доступ до PyPI (за потреби — під час підготовки середовища/залежностей).

# \- У тестах не використовувати реальні дати народження.

# \- Діапазони залежностей у `requirements\*.txt` — навчальні, не lockfile для відтворюваного продакшну.

# 

# \## Фактична інфраструктура лабораторної (VirtualBox)

# 

# У посібнику до архіву описано сценарій із чотирма ВМ, `linux-python`, `deploy-ssh` та адресою `192.168.56.104`. У фактичному прогоні використано таку схему:

# 

# | Роль | Hostname | IP-адреса (DHCP) | Служба Jenkins | Призначення |

# | :--- | :--- | :--- | :--- | :--- |

# | Controller | `jenkins-master` | `192.168.1.168` | `active` (:8080) | Вебінтерфейс, Credentials (`ssh-vladyslav-agent`), запуск пайплайнів |

# | Agent | `jenkins-agent` | `192.168.1.157` | `inactive` | Виконання збірки (`label: jenkins-agent`, Linux amd64, OpenJDK 21) |

# | Deploy Server | `deploy-server` | `192.168.1.135` | `inactive` | Прийом артефактів у `/opt/app` (власник `vladyslav:vladyslav`) |

# 

# \## Покрокова реалізація

# 

# 1\. \*\*Мережа та клонування ВМ:\*\* після клонування усунуто дублювання `hostname` і конфлікти IP (`jenkins-master` під час сесії змінював адресу між `192.168.1.137` та `192.168.1.168`, для `deploy-server` оновлено MAC-адресу та отримано `192.168.1.135`). На вузлах агента й деплою вимкнено локальний `jenkins.service`.

# 2\. \*\*SSH та Credentials:\*\* налаштовано безпарольний доступ по `ed25519` з `jenkins-master` на `jenkins-agent` і `deploy-server`, у Jenkins додано `ssh-vladyslav-agent`.

# 3\. \*\*Перевірка агента (`check-agent`):\*\* пайплайн з `agent { label 'jenkins-agent' }` перевірив `hostname`, `id`, `java -version` (`SUCCESS`).

# 4\. \*\*Пайплайн деплою (`deploy-test`):\*\* оскільки плагін `sshagent` відсутній, використано `withCredentials` + `sshUserPrivateKey` з `scp`/`ssh` у `/opt/app/app.txt` (`SUCCESS`).

# 5\. \*\*SCM та політика гілок:\*\* у репозиторії зберігається `Jenkinsfile` (кодом проєкту з архіву `lifedays`). Запускати збірки слід лише з перевірених комітів у `main` (перший запуск — вручну, далі за потреби polling/webhook).

# 

# \## Скріншоти

# 

# \- `docs/screenshots/01-nodes-online.png` — стан вузлів у Jenkins (`jenkins-agent` онлайн).

# \- `docs/screenshots/02-check-agent.png` — успішний запуск `check-agent`.

# \- `docs/screenshots/03-master-and-deploy-ip.png` — перевірка мережі та `hostname` вузлів.

# \- `docs/screenshots/04-deploy-test-success.png` — лог `deploy-test` і вміст `/opt/app/app.txt`.

