#Aplicación colectivos

## Entidades

### Recorrido
Atributos:
* nombre : string
* descripción : string
* color : string
* ruta : LatLng[]

### Parada
Atributos:
* ubicación : LatLng
* recorridos : recorrido.$nombre[]

### Colectivo
Atributos:
* id : string
* patente : string
* marca : string
* modelo : string
* estado : boolean
* ubicacion : LatLng
* recorridos : recorrido.$key[]

## Funcionalidades

* CRUD recorridos
* CRUD paradas
* CRUD colectivos
* Asignar recorridos a un colectivo
* Marcar como en servicio a un colectivo
* Actualizar ubicación de un colectivo
* Visualizar recorridos
* Visualizar colectivos
* Filtrar recorridos a visualizar



##Componentes

### Admin



