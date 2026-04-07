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
    fontFamily: monospace
    fontSize: 13px
---

erDiagram
  users {
    uuid       id            PK
    varchar     first_name
    varchar     last_name
    varchar     username
    varchar     email
    text        password_hash
    timestamptz created_at_utc
    timestamptz modified_at_utc
  }
  tenant {
    uuid       id         PK
    varchar     name
    timestamptz created_at_utc
    timestamptz modified_at_utc
  }
  tenant_user {
    uuid         tenant_id  PK,FK
    uuid         user_id    PK,FK
    timestamptz  created_at_utc 
  }
  device {
    uuid       id           PK
    uuid         tenant_id    FK
    varchar     name
    inet     ip_address
    varchar        description
    varchar     serial_number
    timestamptz last_seen_at
    timestamptz created_at_utc
    timestamptz modified_at_utc
  }
  led_strip_type {
    serial  id   PK
    varchar name
  }
  led_strip {
    uuid       id             PK
    uuid         tenant_id      FK
    uuid         device_id      FK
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
    timestamptz created_at_utc
    timestamptz modified_at_utc
  }
  scene {
    uuid       id          PK
    uuid         tenant_id   FK
    varchar     name
    text        description
    timestamptz created_at_utc
    timestamptz modified_at_utc
  }
  effect_type {
    uuid       id             PK
    uuid         tenant_id      FK
    varchar     name
    text        description
    bool        is_builtin
    bool        is_implemented
    int         schema_version
    timestamptz created_at_utc
    timestamptz modified_at_utc
  }
  effect_parameter_schema {
    uuid  id             PK
    uuid     effect_type_id FK
    uuid  parent_id FK "NULLABLE"
    varchar key
    int parameter_data_type_id FK
    bool    is_required
    numeric min_value
    numeric max_value
    jsonb   allowed_values
    text    description
  }
  parameter_data_type{
    serial  id
    varchar name
    varchar description
  }
  effect {
    uuid       id                       PK
    uuid         scene_id                 FK
    uuid         led_strip_id                 FK
    uuid         effect_type_id           FK
    jsonb       parameters
    int         parameter_schema_version
    timestamptz created_at_utc
    timestamptz modified_at_utc
  }
  led_state {
    uuid      effect_id  FK
    smallint led_index
    smallint red
    smallint green
    smallint blue
    smallint white
  }
  schedule {
    uuid       id              PK
    uuid         tenant_id       FK
    uuid         scene_id        FK
    varchar     label
    varchar     schedule_type
    timestamptz run_at
    varchar     cron_expression
    bool        is_enabled
    timestamptz created_at_utc
    timestamptz modified_at_utc
  }
  active_state {
    uuid         led_strip_id PK,FK
    uuid         tenant_id    FK    
    uuid         device_id    FK
    uuid         scene_id     FK
    varchar     source
    timestamptz activated_at
  }

  users        ||--o{ tenant_user             : "has"
  tenant       ||--o{ tenant_user             : "has"
  tenant       ||--o{ device                  : "owns"
  tenant       ||--o{ led_strip                   : "owns"
  tenant       ||--o{ scene                   : "owns"
  tenant       ||--o{ schedule                : "owns"
  tenant       ||--o{ active_state            : "owns"
  tenant       |o--o{ effect_type             : "defines"
  device       ||--o{ led_strip                   : "has"
  led_strip_type   ||--o{ led_strip                   : "defines"
  led_strip        ||--o{ effect                  : "used in"
  scene        ||--o{ effect                  : "composed of"
  effect_type  ||--o{ effect                  : "typed as"
  effect_type  ||--o{ effect_parameter_schema : "defines"
  parameter_data_type ||--o{ effect_parameter_schema : "defines"
  effect_parameter_schema ||--o{ effect_parameter_schema : "d"
  effect       ||--o{ led_state               : "has"
  scene        ||--o{ schedule                : "triggered by"
  led_strip        ||--|| active_state            : "current state"
  scene        |o--o{ active_state            : "active on"
  device       ||--o{ active_state            : "last set by"
```
