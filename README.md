# Simulador de cogobierno UNCuyo

Simulador de la composición del Consejo Superior, de los Consejos Directivos y de la Asamblea Universitaria de la Universidad Nacional de Cuyo. Lo usa el taller «Representatividad nodocente y su ponderación electoral en los órganos de gobierno» de la III Jornada del Personal Nodocente (4 de diciembre de 2026).

Trae dos escenarios de referencia (la composición vigente y la aprobada por la Asamblea en 2013, Ord. 1/2014-AU) y un tercero, «Tu propuesta», que parte de lo vigente para que cada usuario pruebe su propia composición. Permite cambiar la cantidad de bancas por claustro y ver en tiempo real:

- la composición y los porcentajes de cada órgano;
- los controles del art. 53 de la Ley 24.521 (docentes ≥ 50 %, mayor representación relativa, representación nodocente);
- la Asamblea Universitaria que resulta, los votos que hacen falta para reformar el Estatuto y el peso de cada claustro en la elección de rector/a;
- la posición de la UNCuyo frente a las demás universidades nacionales (Informe N° 4 de Comunidad Nodocente);
- los artículos del Estatuto que habría que reformar.

## Autoría

Desarrollado por Daniel Garro López para Comunidad Nodocente UNCuyo.

## Estructura

Es una página estática autocontenida: `index.html` con HTML, CSS y JavaScript en línea, sin build ni dependencias, más el logo `logo-comunidad-nodocente.jpg`. Las fuentes se cargan desde Google Fonts.

Para verla en local alcanza con abrir `index.html` en el navegador o con:

```
python3 -m http.server
```

## Despliegue

Vercel la publica tal cual desde la raíz del repo (framework: «Other», sin comando de build y con la raíz como directorio de salida).

## Fuentes

Estatuto Universitario UNCuyo; Ley 24.521, art. 53; Ordenanza 1/2014-AU; Resolución ME 419/2014; Informe N° 4 de Comunidad Nodocente (junio de 2024). Los supuestos de cálculo están detallados al pie de la página.
