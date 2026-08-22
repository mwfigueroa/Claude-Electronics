# Mecánica

El lado mecánico del banco: lo que hay entre la PCB y el mundo real.

## Alcance

| Tema | Qué entra |
|---|---|
| **CAD** | FreeCAD 1.1 (principal), SOLIDWORKS cuando lo pide el cliente o el proveedor |
| **Puente ECAD↔MCAD** | kicad-StepUp: PCB de KiCad 10 → STEP → ensamble en FreeCAD |
| **Gabinetes** | Cotas de montaje, calados para conectores, disipación, accesos de servicio |
| **Sellado** | O-rings, juntas, prensacables, grados IP — crítico en Ushuaia (sal, humedad, viento) |
| **Impresión 3D / mecanizado** | Tolerancias reales por proceso, orientación de capas, materiales |
| **Tornillería y fijaciones** | Métrica, insertos térmicos, torques, separadores |

## Por qué está en un toolkit de electrónica

Porque la mayoría de las fallas de campo no son de silicio: son un prensacable mal
elegido, un gabinete que condensa adentro, un conector que no llega al calado o un
inserto que se zafa con la vibración. La mecánica y la electrónica se validan juntas
o no se validan.

## Estado

Vacío. Se llena con procedimientos y skills a medida que aparezcan en el trabajo real.
