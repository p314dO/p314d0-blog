---
title: Creando redes empresariales en casa
image:
    path: /assets/posts/2026-01-29-mastering-enterprise-networks/1.png
date: 2026-01-29 06:00:00 +/-TTTT
categories: [Networks]
tags: [Networks]
---

## La importancia del Home Lab 

En el mundo de la ciberseguridad, la teoría es el punto de partida, pero la verdadera maestría nace de la práctica constante. Por eso, es importante tener un laboratorio en casa.

Tener un entorno controlado es fundamental para cualquier profesional o entusiasta de la seguridad. Es el espacio donde podemos experimentar, configurar infraestructuras complejas y, lo más importante, "romper" cosas para entender cómo arreglarlas y protegerlas, todo sin poner en riesgo entornos reales.

Para estructurar este camino y profundizar en la arquitectura de redes, me estoy basando en un recurso excepcional: "**Mastering Enterprise Networks**". Este libro ofrece una guía detallada sobre laboratorios de redes empresariales, proporcionando la base necesaria para comprender cómo fluyen los datos y cómo blindar las conexiones corporativas.

Si te interesa fortalecer tus bases técnicas, te comparto el recurso que estoy siguiendo: [Mastering Enterprise Networks](https://eaglepubs.erau.edu/mastering-enterprise-networks-labs/front-matter/introduction-2/).

**Directo al grano!!!**

## Configuración de un entorno GNS3

GNS3 utiliza pocos recursos de hardware y puede emular redes complejas mediante imágenes auténticas.
GNS3 se puede instalar y utilizar en la mayoría de las computadoras portátiles del mercado. Un mejor procesador y más RAM en el equipo anfitrión mejorarán la experiencia con GNS3.

Navegue a GNS3 en [https://www.gns3.com/](Navegue a GNS3 en https://www.gns3.com/)

![Image](./assets/posts/2026-01-29-mastering-enterprise-networks/2.png)

Para este laboratorio en el libro se usa la version de GNS 2.2.54 para VirtualBox.

![Image](./assets/posts/2026-01-29-mastering-enterprise-networks/3.png)

Seleccione Archivo → Importar dispositivo → Importar
![Image](./assets/posts/2026-01-29-mastering-enterprise-networks/4.png)

![Image](./assets/posts/2026-01-29-mastering-enterprise-networks/5.png)

Seleccione el archivo .ova y haga clic en “Abrir”
![Image](./assets/posts/2026-01-29-mastering-enterprise-networks/6.png)

![Image](./assets/posts/2026-01-29-mastering-enterprise-networks/7.png)

Haga clic en Finalizar para aceptar la configuración predeterminada del dispositivo.

![Image](./assets/posts/2026-01-29-mastering-enterprise-networks/8.png)

Ajuste la configuración de red de la VM GNS3 seleccionando la VM y luego seleccionando configuración

![Image](./assets/posts/2026-01-29-mastering-enterprise-networks/9.png)

En la configuración de red, en Adaptador de red 1, seleccione el nombre del adaptador solo para host en la flecha desplegable. SÍ, incluso si el nombre correcto ya está en el cuadro. Simplemente hágalo y haga clic en Aceptar . Si no lo hace, recibirá un error de red al iniciar la máquina virtual.

![Image](./assets/posts/2026-01-29-mastering-enterprise-networks/10.png)

Inicia la máquina virtual GNS3 que instaló para asegurarse de que funcione correctamente. 
