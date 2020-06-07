# Patrón Circuit Breaker - Hystrix
El patrón Circuit Breaker permite definir políticas de tolerancia a fallos en aplicaciones de microservicio. Para efectos del ejemplo se realiza con Hystrix (De SpringCloud) y en este caso lo que haremos es: 
1. Instalar dependencias e incluirlas en el proyecto, 2. Modificar servicio para que falle y 3. Generar método alternativo

1. Instalar dependencias e incluirlas en el proyecto
`<dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
        </dependency>`
2. Modificar servicio para que falle

3. Generar método alternativo
