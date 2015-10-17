### Básico
* Proyecto en Google Code: https://code.google.com/p/yaml-cpp/
* Proyecto en GitHub:  https://github.com/jbeder/yaml-cpp
* Versión usada: https://github.com/jbeder/yaml-cpp/releases/tag/release-0.3.0

### Tutoriales
* Uso básico: https://code.google.com/p/yaml-cpp/wiki/Tutorial

### Instalación de librería
`wget https://github.com/jbeder/yaml-cpp/archive/release-0.3.0.zip`

`unzip release-0.3.0.zip`

`cd yaml-cpp-release-0.3.0`

`mkdir build`

`cd build`

`cmake ..`

`make`

`cp libyaml-cpp.a /usr/lib`

`cd ../..`

`rm -rf yaml-cpp-release-0.3.0`

`rm release-0.3.0.zip`

### Creación de un archivo de configuración desde consola
_(Se puede cambiar el valor de ip y port por el deseado)_

`printf '# Configuración de conexión\nip: 127.0.0.1\nport: 8080' >config.yml`
