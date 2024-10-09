# Notify Teams on PR Events

Este flujo de trabajo de GitHub Actions está diseñado para enviar notificaciones a Microsoft Teams sobre eventos específicos relacionados con Pull Requests (PR). Este archivo se activa en los siguientes eventos de PR: abiertos, cerrados, reabiertos y sincronizados.

## 1. Activador del flujo de trabajo

```yaml
on:
  pull_request:
    types: [opened, closed, reopened, synchronize]
```

### Descripción
Este bloque especifica que el flujo de trabajo se activará cuando se produzcan los eventos de Pull Request mencionados. Se ejecutará cada vez que un PR se abra, cierre, reabra o se sincronice.

## 2. Definición de trabajos

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

### Descripción
Aquí se define un trabajo llamado `build`, que se ejecutará en un entorno de Ubuntu más reciente.

## 3. Pasos del trabajo

### 3.1. Clonar el repositorio

```yaml
- name: Check out the repository
  uses: actions/checkout@v2
```

#### Descripción
Este paso utiliza la acción `checkout` para clonar el repositorio donde se ejecuta el flujo de trabajo, lo que permite acceder al código fuente.

### 3.2. Configurar JDK

```yaml
- name: Set up JDK
  uses: actions/setup-java@v2
  with:
    java-version: '11'
    distribution: 'adopt'
```

#### Descripción
Este paso configura el entorno de Java. Se utiliza la versión 11 de Java y la distribución adoptada para garantizar que el proyecto de Gradle pueda compilarse correctamente.

### 3.3. Construir con Gradle

```yaml
- name: Build with Gradle
  run: cd Argos && ./gradlew build
```

#### Descripción
Este paso navega al directorio `Argos` y ejecuta el comando de construcción de Gradle. Si la construcción falla, se enviará una notificación a Teams.

### 3.4. Enviar notificación de falla en la construcción de PR

```yaml
- name: Send PR Failed Notification to Teams
  if: failure()
  run: |
    if [[ ${{ github.event.pull_request.requested_reviewers }} ]]; then
      reviewers="${{ join(github.event.pull_request.requested_reviewers.*.login, ', ') }}"
    else
      reviewers="No reviewers assigned"
    fi
    
    if [[ ${{ github.event.pull_request.labels }} ]]; then
      labels="${{ join(github.event.pull_request.labels.*.name, ', ') }}"
    else
      labels="No labels assigned"
    fi
    
    curl -X POST -H "Content-type: application/json" \
    --data '{
      "@type": "MessageCard",
      "@context": "http://schema.org/extensions",
      "themeColor": "D50000",
      "summary": "Pull Request Build Failed",
      "sections": [{
          "activityTitle": "Pull Request Build Failed",
          "activitySubtitle": "Failed for: '${{ github.event.pull_request.user.login }}'",
          "facts": [{
              "name": "Title",
              "value": "${{ github.event.pull_request.title }}"
          }, {
              "name": "URL",
              "value": "${{ github.event.pull_request.html_url }}"
          }, {
              "name": "Added Lines",
              "value": "${{ github.event.pull_request.additions }}"
          }, {
              "name": "Deleted Lines",
              "value": "${{ github.event.pull_request.deletions }}"
          }, {
              "name": "Opened by",
              "value": "${{ github.event.pull_request.user.login }}"
          }, {
              "name": "Reviewer(s)",
              "value": "'"${reviewers}"'"
          }, {
              "name": "Label(s)",
              "value": "'"${labels}"'"
          }]
      }]
    }' \
    https://jalafoundation.webhook.office.com/webhookb2/...
```

#### Descripción
Este paso envía una notificación a Microsoft Teams si la construcción del PR falla. Incluye información sobre el título del PR, el URL, las líneas añadidas y eliminadas, el usuario que lo abrió, así como los revisores y etiquetas asignados.

## 4. Notificaciones para eventos de PR específicos

### 4.1. Notificación cuando se abre un PR

```yaml
- name: Send PR Opened Notification to Teams
  if: github.event.action == 'opened'
  run: |
    ...
```

#### Descripción
Este paso envía una notificación a Teams cuando un PR es abierto. Incluye detalles como el título del PR, el URL, las líneas añadidas y eliminadas, revisores y etiquetas asignadas.

### 4.2. Notificación cuando un PR es fusionado

```yaml
- name: Send PR Merged Notification to Teams
  if: github.event.action == 'closed' && github.event.pull_request.merged == true
  run: |
    ...
```

#### Descripción
Se envía una notificación a Teams cuando un PR es cerrado y ha sido fusionado. Esta notificación incluye información sobre quién realizó la fusión, así como detalles sobre el PR.

### 4.3. Notificación cuando un PR es cerrado sin fusionar

```yaml
- name: Send PR Closed Notification to Teams
  if: github.event.action == 'closed' && github.event.pull_request.merged == false
  run: |
    ...
```

#### Descripción
Este paso envía una notificación a Teams si un PR se cierra sin ser fusionado. Proporciona detalles sobre el PR y la razón por la cual fue cerrado.

---

Link - Teams Pull request:
https://jalafoundation.webhook.office.com/webhookb2/fb5ff65e-a111-473c-94a8-f007ade190b5@1f9b1311-c757-4228-b0e2-7d4ade7932aa/IncomingWebhook/ca4136655b5a4a65845fce85eb0aa5cf/4a7791ac-3077-4917-a0d1-4d1b3b5537a3/V2Oal8Aj5KqRlXVCll-Pky6RDVADlZIhMYU716aan5hL81

