# Design
Using PostgreSQL

# ER Diagram

```mermaid
---
config:
  theme: base
  themeVariables:
    darkMode: true
    background: '#000000'
    mainBkg: '#0d1117'
    primaryColor: '#007b7b'
    primaryTextColor: '#ffffff'
    primaryBorderColor: '#00cccc'
    secondaryColor: '#0d1117'
    secondaryTextColor: '#ffffff'
    tertiaryColor: '#0d1117'
    tertiaryTextColor: '#ffffff'
    lineColor: '#cccccc'
    textColor: '#ffffff'
    attributeBackgroundColorEven: '#0d1117'
    attributeBackgroundColorOdd: '#161b22'
    fontFamily: monospace
    fontSize: 13px
---

erDiagram
  users {
    serial      id            PK
    varchar     username
    varchar     email
    text        password_hash
    timestamptz created_at
    timestamptz updated_at
  }
  device {
    serial      id           PK
    int         user_id      FK
    varchar     hostname
    text        description
    timestamptz last_seen_at
    timestamptz created_at
    timestamptz updated_at
  }
  strip_type {
    serial  id   PK
    varchar name
  }
  strip {
    serial      id             PK
    int         user_id        FK
    int         device_id      FK
    int         strip_type_id  FK
    varchar     name
    smallint    gpio_pin
    smallint    led_count
    int         frequency
    smallint    dma_channel
    smallint    brightness
    bool        invert
    smallint    voltage
    int         max_current_ma
    timestamptz created_at
    timestamptz updated_at
  }
  scene {
    serial      id          PK
    int         user_id     FK
    varchar     name
    text        description
    timestamptz created_at
    timestamptz updated_at
  }
  effect_type {
    serial      id             PK
    int         user_id        FK
    varchar     name
    text        description
    bool        is_builtin
    bool        is_implemented
    timestamptz created_at
    timestamptz updated_at
  }
  effect_parameter_schema {
    serial  id             PK
    int     effect_type_id FK
    varchar key
    varchar data_type
    bool    required
    numeric min_value
    numeric max_value
    jsonb   allowed_values
    text    description
  }
  effect {
    serial      id             PK
    int         scene_id       FK
    int         strip_id       FK
    int         effect_type_id FK
    jsonb       parameters
    timestamptz created_at
    timestamptz updated_at
  }
  led_state {
    int      effect_id  FK
    smallint led_index
    smallint red
    smallint green
    smallint blue
    smallint white
  }
  schedule {
    serial      id              PK
    int         user_id         FK
    int         scene_id        FK
    varchar     label
    varchar     schedule_type
    timestamptz run_at
    varchar     cron_expression
    bool        is_active
    timestamptz created_at
    timestamptz updated_at
  }
  active_state {
    int         strip_id     FK
    int         user_id      FK
    int         device_id    FK
    int         scene_id     FK
    varchar     source
    timestamptz activated_at
  }

  users        ||--o{ device                  : "owns"
  users        ||--o{ strip                   : "owns"
  users        ||--o{ scene                   : "owns"
  users        ||--o{ schedule                : "owns"
  users        ||--o{ active_state            : "owns"
  users        |o--o{ effect_type             : "defines"
  device       ||--o{ strip                   : "has"
  strip_type   ||--o{ strip                   : "defines"
  strip        ||--o{ effect                  : "used in"
  scene        ||--o{ effect                  : "composed of"
  effect_type  ||--o{ effect                  : "typed as"
  effect_type  ||--o{ effect_parameter_schema : "defines"
  effect       ||--o{ led_state               : "has"
  scene        ||--o{ schedule                : "triggered by"
  strip        ||--|| active_state            : "current state"
  scene        |o--o{ active_state            : "active on"
  device       ||--o{ active_state            : "last set by"
```
