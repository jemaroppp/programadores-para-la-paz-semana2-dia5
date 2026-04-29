# Programadores para la Paz – Semana 2 Día 5

## Project
Static HTML/CSS form ("Formulario Participa") for a community participation activity.

## Structure
- `semana2/index.html` – main form page
- `semana2/styles.css` – styles
- `semana2/checklist-accesibilidad.txt` – accessibility checklist
- `semana2/reflexion-verificacion.txt` – reflection text
- `instrucciones/` – activity instructions
- `README.md` – activity overview and student workflow

## Run
A workflow named "Start application" serves the `semana2/` directory as static files on port 5000 using Python's built-in HTTP server:

```
python3 -m http.server 5000 --bind 0.0.0.0 --directory semana2
```

## Deployment
Configured for autoscale static hosting via the same Python HTTP server command.
