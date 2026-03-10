# ES ADD-ON

### Paso 1
Para añadir ropa en formato **Add-on**, primero necesitas descargar el **pack de ropa**.

Este pack puede venir de dos formas:

1. Ya preparado para **FiveM**
2. Solo con los **modelos originales**

Normalmente encontrarás archivos como estos:

```
pack_ropa
├─ berd_000_u.ydd
├─ berd_000_u.ytd
└─ archivo.ymt
```

Estos archivos representan:

- `.ydd` → modelo 3D de la ropa
- `.ytd` → textura de la ropa
- `.ymt` → archivo que define el DLC de ropa

Este tutorial está pensado para cuando **el pack NO está preparado para FiveM**.


---

### Paso 2
Primero debemos **identificar los archivos del pack**.

Ejemplo de archivos dentro del pack:

```
pack_ropa
├─ berd_000_u.ydd
└─ berd_000_u.ytd
```

o por ejemplo:

```
pack_ropa
├─ hand_000_u.ydd
└─ hand_diff_000_b_uni.ytd
```

Donde:

- `.ydd` → modelo 3D
- `.ytd` → textura del modelo


---

### Paso 3
Ahora tendremos que **renombrar los archivos** para convertirlos en **Add-on**.

Formato correcto:

```
nombreDLC^nombre_archivo.ydd
nombreDLC^nombre_archivo.ytd
```

El símbolo utilizado es:

```
^
```


---

### Paso 4
Ejemplo práctico.

Archivos originales:

```
pack_ropa
├─ berd_000_u.ydd
└─ berd_000_u.ytd
```

Después de renombrarlos:

```
pack_ropa
├─ ejemplo1^berd_000_u.ydd
└─ ejemplo1^berd_000_u.ytd
```

Ejemplo femenino:

```
pack_ropa
├─ ejemplo_2^hand_000_u.ydd
└─ ejemplo_2^hand_diff_000_b_uni.ytd
```


---

### Paso 5
Crear el archivo **.meta**.

Nombre del archivo:

```
mp_m_freemode_01_nombreDLC.meta
```

Ejemplo:

```
mp_m_freemode_01_ejemplo1.meta
```

Para personaje femenino:

```
mp_f_freemode_01_nombreDLC.meta
```

Ejemplo:

```
mp_f_freemode_01_ejemplo_2.meta
```


---

### Paso 6
Meta para **personaje masculino**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ShopPedApparel>
    <pedName>mp_m_freemode_01</pedName>
    <dlcName>ejemplo1</dlcName>
    <fullDlcName>mp_m_freemode_01_ejemplo1</fullDlcName>
    <eCharacter>SCR_CHAR_MULTIPLAYER</eCharacter>
    <creatureMetaData>mp_creaturemetadata_m_ejemplo1</creatureMetaData>
    <pedOutfits>
    </pedOutfits>
    <pedComponents>
    </pedComponents>
    <pedProps>
    </pedProps>
</ShopPedApparel>
```


---

### Paso 7
Meta para **personaje femenino**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ShopPedApparel>
    <pedName>mp_f_freemode_01</pedName>
    <dlcName>ejemplo_2</dlcName>
    <fullDlcName>mp_f_freemode_01_ejemplo_2</fullDlcName>
    <eCharacter>SCR_CHAR_MULTIPLAYER_F</eCharacter>
    <creatureMetaData>mp_creaturemetadata_f_ejemplo_2</creatureMetaData>
    <pedOutfits>
    </pedOutfits>
    <pedComponents>
    </pedComponents>
    <pedProps>
    </pedProps>
</ShopPedApparel>
```


---

### Paso 8
Crear el archivo **fxmanifest.lua**

```lua
fx_version 'cerulean'
game 'gta5'

author 'Tu Nombre'

files {
  'mp_m_freemode_01_ejemplo1.meta',
  'mp_f_freemode_01_ejemplo_2.meta'
}

data_file 'SHOP_PED_APPAREL_META_FILE' 'mp_m_freemode_01_ejemplo1.meta'
data_file 'SHOP_PED_APPAREL_META_FILE' 'mp_f_freemode_01_ejemplo_2.meta'
```


---

### Paso 9
Estructura final del recurso:

```
ejemplo_2
├─ fxmanifest.lua
├─ mp_f_freemode_01_ejemplo_2.meta
└─ stream
   ├─ mp_f_freemode_01_ejemplo_2.ymt
   ├─ ejemplo_2^hand_000_u.ydd
   └─ ejemplo_2^hand_diff_000_b_uni.ytd
```


---

### Paso 10
Colocar el recurso en la carpeta **resources** del servidor:

```
resources
└─ ejemplo_2
   ├─ fxmanifest.lua
   ├─ mp_f_freemode_01_ejemplo_2.meta
   └─ stream
      ├─ mp_f_freemode_01_ejemplo_2.ymt
      ├─ ejemplo_2^hand_000_u.ydd
      └─ ejemplo_2^hand_diff_000_b_uni.ytd
```

Añadir al `server.cfg`:

```
ensure ejemplo_2
```


---

# ES REPLACE

### Paso 1
Para añadir ropa en formato **Replace**, primero necesitas descargar el **pack de ropa**.

Ejemplo de pack:

```
mp_m_freemode_01_mp_m_vinewood
├─ jbib_002_u.ydd
└─ jbib_002_u.ytd
```

Si el pack está dividido:

```
pack_ropa
├─ peds
│  └─ ropa
└─ props
   └─ accesorios
```

- **PEDS** → ropa (camisetas, chaquetas, pantalones)
- **PROPS** → accesorios (gorras, gafas, relojes)


---

### Paso 2
Identificar los archivos:

```
mp_m_freemode_01_mp_m_vinewood
├─ jbib_002_u.ydd
└─ jbib_002_u.ytd
```

- `.ydd` → modelo
- `.ytd` → textura


---

### Paso 3
Copiar el **nombre de la carpeta**.

```
mp_m_freemode_01_mp_m_vinewood
```


---

### Paso 4
Añadir el símbolo:

```
^
```

Resultado:

```
mp_m_freemode_01_mp_m_vinewood^
```


---

### Paso 5
Renombrar los archivos.

Antes:

```
mp_m_freemode_01_mp_m_vinewood
├─ jbib_002_u.ydd
└─ jbib_002_u.ytd
```

Después:

```
mp_m_freemode_01_mp_m_vinewood
├─ mp_m_freemode_01_mp_m_vinewood^jbib_002_u.ydd
└─ mp_m_freemode_01_mp_m_vinewood^jbib_002_u.ytd
```


---

### Paso 6
Mover la carpeta a **stream**.

```
recurso_ropa
└─ stream
   └─ mp_m_freemode_01_mp_m_vinewood
      ├─ mp_m_freemode_01_mp_m_vinewood^jbib_002_u.ydd
      └─ mp_m_freemode_01_mp_m_vinewood^jbib_002_u.ytd
```


---

# EN ADD-ON

### Step 1
To add clothing in **Add-on** format, first download the **clothing pack**.

Example pack:

```
clothing_pack
├─ berd_000_u.ydd
├─ berd_000_u.ytd
└─ file.ymt
```

Files mean:

- `.ydd` → 3D model
- `.ytd` → texture
- `.ymt` → clothing DLC configuration


---

### Step 2
Identify the files:

```
clothing_pack
├─ berd_000_u.ydd
└─ berd_000_u.ytd
```


---

### Step 3
Rename the files using this format:

```
dlcName^file_name.ydd
dlcName^file_name.ytd
```


---

### Step 4
Example:

Before:

```
clothing_pack
├─ berd_000_u.ydd
└─ berd_000_u.ytd
```

After:

```
clothing_pack
├─ example1^berd_000_u.ydd
└─ example1^berd_000_u.ytd
```


---

### Step 5
Create the **.meta** file.

Example:

```
mp_m_freemode_01_example1.meta
```


---

### Step 6
Create **fxmanifest.lua**

```lua
fx_version 'cerulean'
game 'gta5'

author 'Your Name'

files {
  'mp_m_freemode_01_example1.meta'
}

data_file 'SHOP_PED_APPAREL_META_FILE' 'mp_m_freemode_01_example1.meta'
```


---

### Step 7
Final structure:

```
example1
├─ fxmanifest.lua
├─ mp_m_freemode_01_example1.meta
└─ stream
   ├─ mp_m_freemode_01_example1.ymt
   ├─ example1^berd_000_u.ydd
   └─ example1^berd_000_u.ytd
```


---

# EN REPLACE

### Step 1
Download the **clothing pack**.

Example:

```
mp_m_freemode_01_mp_m_vinewood
├─ jbib_002_u.ydd
└─ jbib_002_u.ytd
```


---

### Step 2
Identify the files:

```
mp_m_freemode_01_mp_m_vinewood
├─ jbib_002_u.ydd
└─ jbib_002_u.ytd
```


---

### Step 3
Copy the **folder name**:

```
mp_m_freemode_01_mp_m_vinewood
```


---

### Step 4
Add the symbol:

```
^
```

Result:

```
mp_m_freemode_01_mp_m_vinewood^
```


---

### Step 5
Rename the files.

Before:

```
mp_m_freemode_01_mp_m_vinewood
├─ jbib_002_u.ydd
└─ jbib_002_u.ytd
```

After:

```
mp_m_freemode_01_mp_m_vinewood
├─ mp_m_freemode_01_mp_m_vinewood^jbib_002_u.ydd
└─ mp_m_freemode_01_mp_m_vinewood^jbib_002_u.ytd
```


---

### Step 6
Move the folder to **stream**:

```
clothing_resource
└─ stream
   └─ mp_m_freemode_01_mp_m_vinewood
      ├─ mp_m_freemode_01_mp_m_vinewood^jbib_002_u.ydd
      └─ mp_m_freemode_01_mp_m_vinewood^jbib_002_u.ytd
```