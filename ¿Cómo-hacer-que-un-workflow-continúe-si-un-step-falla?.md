Si necesitas que  el estatus de un pipeline (workflow) sea Success, a pesar de que algún Step falle, puedes usar el siguiente comando:
`continue-on-error:true` en el step que genera la falla. Esto hará que el Workflow continúe ejecutando todos los step y su estado sea Success.

Aunque el estado sea Success, el reporte en actions del workflow igualmente mostrará el reporte de errores que ocurrieron, pero gracias al comando el workflow no parará y seguirá ejecutándose.

Puedes ver ésta y más funciones de Actions de Github aquí: [Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepscontinue-on-error)