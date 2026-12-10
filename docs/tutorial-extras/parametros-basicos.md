# Parametros Basicos

### `BusinessModel`

Modelo de negocio del usuario

*Ejemplo:* B2B

**Se usa en TODOS los eventos**

### `nombre_pantalla`

nombre de la pantalla que se esta visualizando

*Ejemplo:* licores/aguardientes

**Se usa en los siguientes eventos:**

- [`screen_view`](../tutorial-basics/eventos.md#screen_view)
- [`form_start`](../tutorial-basics/eventos.md#form_start)
- [`form_abandoned`](../tutorial-basics/eventos.md#form_abandoned)
- [`login`](../tutorial-basics/eventos.md#login)
- [`search`](../tutorial-basics/eventos.md#search)
- [`sign_up`](../tutorial-basics/eventos.md#sign_up)
- [`account_management`](../tutorial-basics/eventos.md#account_management)
- [`filter`](../tutorial-basics/eventos.md#filter)
- [`sort`](../tutorial-basics/eventos.md#sort)
- [`product_image`](../tutorial-basics/eventos.md#product_image)
- [`confirmar_ubicacion`](../tutorial-basics/eventos.md#confirmar_ubicacion)
- [`verification`](../tutorial-basics/eventos.md#verification)
- [`chat_help`](../tutorial-basics/eventos.md#chat_help)
- [`guest_session`](../tutorial-basics/eventos.md#guest_session)
- [`scroll`](../tutorial-basics/eventos.md#scroll)


### `dispositivo`

Nombre del dispositivo donde se esta navegando

*Ejemplo:* Iphone 13 

**Se usa en los siguientes eventos:**

- [`screen_view`](../tutorial-basics/eventos.md#screen_view)
- [`form_start`](../tutorial-basics/eventos.md#form_start)
- [`form_abandoned`](../tutorial-basics/eventos.md#form_abandoned)
- [`login`](../tutorial-basics/eventos.md#login)
- [`search`](../tutorial-basics/eventos.md#search)
- [`sign_up`](../tutorial-basics/eventos.md#sign_up)
- [`account_management`](../tutorial-basics/eventos.md#account_management)
- [`filter`](../tutorial-basics/eventos.md#filter)
- [`sort`](../tutorial-basics/eventos.md#sort)
- [`product_image`](../tutorial-basics/eventos.md#product_image)
- [`confirmar_ubicacion`](../tutorial-basics/eventos.md#confirmar_ubicacion)
- [`verification`](../tutorial-basics/eventos.md#verification)
- [`chat_help`](../tutorial-basics/eventos.md#chat_help)
- [`guest_session`](../tutorial-basics/eventos.md#guest_session)
- [`scroll`](../tutorial-basics/eventos.md#scroll)


### `sistema_operativo`

Nombre OS donde se esta navegando

*Ejemplo:* Android 14

**Se usa en los siguientes eventos:**

- [`screen_view`](../tutorial-basics/eventos.md#screen_view)
- [`form_start`](../tutorial-basics/eventos.md#form_start)
- [`form_abandoned`](../tutorial-basics/eventos.md#form_abandoned)
- [`login`](../tutorial-basics/eventos.md#login)
- [`search`](../tutorial-basics/eventos.md#search)
- [`sign_up`](../tutorial-basics/eventos.md#sign_up)
- [`account_management`](../tutorial-basics/eventos.md#account_management)
- [`filter`](../tutorial-basics/eventos.md#filter)
- [`sort`](../tutorial-basics/eventos.md#sort)
- [`product_image`](../tutorial-basics/eventos.md#product_image)
- [`confirmar_ubicacion`](../tutorial-basics/eventos.md#confirmar_ubicacion)
- [`verification`](../tutorial-basics/eventos.md#verification)
- [`chat_help`](../tutorial-basics/eventos.md#chat_help)
- [`guest_session`](../tutorial-basics/eventos.md#guest_session)
- [`scroll`](../tutorial-basics/eventos.md#scroll)


### `nombre_dia`

Nombre del dia de la semana

*Ejemplo:* Miercoles

**Se usa en los siguientes eventos:**

- [`screen_view`](../tutorial-basics/eventos.md#screen_view)
- [`form_start`](../tutorial-basics/eventos.md#form_start)
- [`form_abandoned`](../tutorial-basics/eventos.md#form_abandoned)
- [`login`](../tutorial-basics/eventos.md#login)
- [`search`](../tutorial-basics/eventos.md#search)
- [`sign_up`](../tutorial-basics/eventos.md#sign_up)
- [`account_management`](../tutorial-basics/eventos.md#account_management)
- [`filter`](../tutorial-basics/eventos.md#filter)
- [`sort`](../tutorial-basics/eventos.md#sort)
- [`product_image`](../tutorial-basics/eventos.md#product_image)
- [`confirmar_ubicacion`](../tutorial-basics/eventos.md#confirmar_ubicacion)
- [`verification`](../tutorial-basics/eventos.md#verification)
- [`chat_help`](../tutorial-basics/eventos.md#chat_help)
- [`guest_session`](../tutorial-basics/eventos.md#guest_session)
- [`scroll`](../tutorial-basics/eventos.md#scroll)


### `form_id`

ID del formulario que se esta diligenciando

*Ejemplo:* login_form

**Se usa en los siguientes eventos:**


- [`form_start`](../tutorial-basics/eventos.md#form_start)
- [`form_abandoned`](../tutorial-basics/eventos.md#form_abandoned)



### `form_name`

Nombre del formulario que se esta diligenciando

*Ejemplo:* Formulario de Login

**Se usa en los siguientes eventos:**

- [`form_start`](../tutorial-basics/eventos.md#form_start)
- [`form_abandoned`](../tutorial-basics/eventos.md#form_abandoned)


### `method`

Tipo de Inicio de Sesion o de creacion de la cuenta ( dependiendo del evento que lo este llamando)

*Ejemplo:* Google

**Se usa en los siguientes eventos:**

- [`login`](../tutorial-basics/eventos.md#login)
- [`sign_up`](../tutorial-basics/eventos.md#sign_up)


### `search_term`

El termino o palabras usadas en la busqueda

*Ejemplo:* deteregentes+para+lavadora

**Se usa en los siguientes eventos:**

- [`search`](../tutorial-basics/eventos.md#search)


### `account_action`

Accion tomada dentro de las acciones relacionadas a la recuperacion de la cuenta. Debe tomar SOLO uno de estos valores:`account_active`,`recover _user`,`recover_pass`,`change_pass`,`success_user`, `success_pass`

*Ejemplo:* `account_active`

**Se usa en los siguientes eventos:**

- [`account_management`](../tutorial-basics/eventos.md#account_management)


### `action`

Tipo de accion ejecutada en algun control ( filtro u ordenador) o en algun flotante ( popUps). Dependiendo del evento puede tomar  alguno de estos  valores: `open`, `close`,`run`, `clean`, `verification_falied`, `verification_success`,`verification_requested`

*Ejemplo:* `open`

**Se usa en los siguientes eventos:**


- [`filter`](../tutorial-basics/eventos.md#filter)
- [`sort`](../tutorial-basics/eventos.md#sort)
- [`product_image`](../tutorial-basics/eventos.md#product_image)
- [`confirmar_ubicacion`](../tutorial-basics/eventos.md#confirmar_ubicacion)
- [`verification`](../tutorial-basics/eventos.md#verification)


### `selected_parent`

Si `action` toma el valor `run` este parametro debe tomar un valor que varia dependiendo el evento que lo esta llamado.

*Ejemplo:* `fabrica licores cundinamarca`

**Se usa en los siguientes eventos:**

- [`filter`](../tutorial-basics/eventos.md#filter)
- [`sort`](../tutorial-basics/eventos.md#sort)
- [`product_image`](../tutorial-basics/eventos.md#product_image)
- [`confirmar_ubicacion`](../tutorial-basics/eventos.md#confirmar_ubicacion)


### `selected_child`

Si `action` toma el valor `run` este parametro debe tomar un valor que varia dependiendo el evento que lo esta llamado.

*Ejemplo:* `nectar`

**Se usa en los siguientes eventos:**

- [`filter`](../tutorial-basics/eventos.md#filter)
- [`confirmar_ubicacion`](../tutorial-basics/eventos.md#confirmar_ubicacion)

### `index`

Es el indice o la pagina en la que se hace scroll

*Ejemplo:* 2

**Se usa en los siguientes eventos:**

- [`scroll`](../tutorial-basics/eventos.md#scroll)

### `knowledge_library_id`

ID del articulo de la biblioteca de conocimiento que se esta visualizando

*Ejemplo:* fdsa45fds45f4s5454

**Se usa en los siguientes eventos:**

- [`view_knowledge_library`](../tutorial-basics/eventos.md#view_knowledge_library)
- [`download_knowledge_library`](../tutorial-basics/eventos.md#download_knowledge_library)
- [`rate_knowledge_library`](../tutorial-basics/eventos.md#rate_knowledge_library)

### `knowledge_library_title`

Titulo del articulo de la biblioteca de conocimiento que se esta visualizando

*Ejemplo:* Como hacer un trago

**Se usa en los siguientes eventos:**

- [`view_knowledge_library`](../tutorial-basics/eventos.md#view_knowledge_library)
- [`download_knowledge_library`](../tutorial-basics/eventos.md#download_knowledge_library)
- [`rate_knowledge_library`](../tutorial-basics/eventos.md#rate_knowledge_library)

### `knowledge_library_description`

Descripcion del articulo de la biblioteca de conocimiento que se esta visualizando

*Ejemplo:* Aprende a preparar un delicioso trago con nuestros expertos.

**Se usa en los siguientes eventos:**

- [`view_knowledge_library`](../tutorial-basics/eventos.md#view_knowledge_library)
- [`download_knowledge_library`](../tutorial-basics/eventos.md#download_knowledge_library)
- [`rate_knowledge_library`](../tutorial-basics/eventos.md#rate_knowledge_library)

### `customer_identification`

Identificacion del cliente

*Ejemplo:* 12345678

**Se usa en los siguientes eventos:**

- [`view_knowledge_library`](../tutorial-basics/eventos.md#view_knowledge_library)
- [`download_knowledge_library`](../tutorial-basics/eventos.md#download_knowledge_library)
- [`rate_knowledge_library`](../tutorial-basics/eventos.md#rate_knowledge_library)
- [`deeplink`](../tutorial-basics/eventos.md#deeplink)

### `rating`

Valor de la calificacion dada por el usuario al articulo (valor entre 1 y 5)

*Ejemplo:* 4

**Se usa en los siguientes eventos:**

- [`rate_knowledge_library`](../tutorial-basics/eventos.md#rate_knowledge_library)

### `elapsed_time`

Tiempo en segundos que el usuario paso en la pantalla

*Ejemplo:* 3.5448445

**Se usa en los siguientes eventos:**

- [`screen_view_elapsed_time`](../tutorial-basics/eventos.md#screen_view_elapsed_time)

### `masonry_enabled`

Indica si la vista de grilla (Masonry) está habilitada

*Ejemplo:* true

**Se usa en los siguientes eventos:**

- [`masonry_toggle`](../tutorial-basics/eventos.md#masonry_toggle)

---

### `campaign_name`

Nombre de la campaña del deeplink

*Ejemplo:* promo_navidad

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)


### `channel`

Canal de origen del deeplink

*Ejemplo:* email

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)


### `product_reference`

Codigo de referencia del producto al que apunta el deeplink

*Ejemplo:* REF-001

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)


### `category_name`

Nombre de la categoria a la que apunta el deeplink

*Ejemplo:* Aguardientes

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)


### `department_name`

Nombre del departamento al que pertenece la categoria del deeplink

*Ejemplo:* Licores

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)


### `manufacturer_name`

Nombre del fabricante al que apunta el deeplink

*Ejemplo:* FLA

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)


### `customer_name`

Nombre completo del cliente

*Ejemplo:* Diego Torres

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)


### `customer_branch_office_code`

Codigo de la sucursal del cliente

*Ejemplo:* BOG-01

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)


### `customer_branch_office_description`

Descripcion de la sucursal del cliente

*Ejemplo:* Bogota Norte

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)


### `customer_cluster`

Cluster al que pertenece el cliente

*Ejemplo:* Cluster A

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)


### `date`

Fecha y hora en que se registro el evento

*Ejemplo:* 2025-01-03 10:30:00

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)
- [`masonry_toggle`](../tutorial-basics/eventos.md#masonry_toggle)

### `coupon`

Codigo del cupon al que apunta el deeplink

*Ejemplo:* CUPON12345

**Se usa en los siguientes eventos:**

- [`deeplink`](../tutorial-basics/eventos.md#deeplink)

### `input_method`

El metodo de entrada usado en la busqueda en Web

*Ejemplo:* voice

**Se usa en los siguientes eventos:**

- [`search`](../tutorial-basics/eventos.md#search)

### `input_mode`

El metodo de entrada usado en la busqueda en App

*Ejemplo:* voice

**Se usa en los siguientes eventos:**

- [`search`](../tutorial-basics/eventos.md#search)

### `voice_step`

Cuando se activa la busqueda por voz: started, permission_denied, no_speech, error o submitted

*Ejemplo:* started

**Se usa en los siguientes eventos:**

- [`voice_search`](../tutorial-basics/eventos.md#voice_search)

### `voice_error`

Código del error. Solo viene con permission_denied, no_speech o error

*Ejemplo:* not-allowed

**Se usa en los siguientes eventos:**

- [`voice_search`](../tutorial-basics/eventos.md#voice_search)