# Patrón Circuit Breaker - Hystrix
![patronCircuitBreaker](https://i.ytimg.com/vi/ADHcBxEXvFA/hqdefault.jpg)

El patrón Circuit Breaker permite definir políticas de tolerancia a fallos en aplicaciones de microservicio. Para efectos del ejemplo se realiza con Hystrix (De SpringCloud)
para más información sobre el tema en:[https://www.oscarblancarteblog.com/2018/12/04/circuit-breaker-pattern/](url_circuit_breaker)

para ver el ejemplo de código [aquí](https://github.com/tecnologias-aprendizaje/curso-udemy-microservicios/commit/87e4552fd3f086af3f83ed04371d33474fdeffdd)

En este caso lo que haremos es: 
1. Instalar dependencias e incluirlas en el proyecto, 2. Modificar servicio para que falle y 3. Generar método alternativo
## SOLUCIÓN

***

1. Instalar dependencias e incluirlas en el proyecto
En el archivo pom.xml en proyecto: Items
`<dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
        </dependency>`
y en el archivo SpringbootServicioItemApplication
<img src="https://i.ibb.co/0mbdjdk/add-circuit-breackers.png" alt="add-circuit-breackers" border="0">

2. Modificar controlador Productos para que falle
<img src="https://i.ibb.co/64ynKZx/falle-Producto.png" alt="falle-Producto" border="0">
3. Generar método alternativo en controlador Items
<img src="https://i.ibb.co/FYNt5YG/metodo-Alternativo.png" alt="metodo-Alternativo" border="0">