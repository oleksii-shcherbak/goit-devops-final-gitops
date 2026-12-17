# GitOps для фінального проєкту GoIT DevOps

Argo CD читає Helm-чарт Django з гілки `main`. Jenkins оновлює репозиторій образу ECR і тег коміту у `charts/django-app/values.yaml`.

[Інфраструктура та інструкція запуску](https://github.com/oleksii-shcherbak/goit-devops-hw/tree/final-project)

Після видалення ECR поверніть `image.repository` до `""`, а `image.tag` до `pending`. Наступна збірка Jenkins запише URL нового реєстру й тег образу.
