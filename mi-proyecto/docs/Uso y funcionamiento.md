# 3. Funcionamiento y Operaciones de Seguridad

La fase operativa se centra en la detección temprana y la respuesta eficaz.

### Respuesta a Incidentes (NIST SP 800-61)
Cuando ocurre una brecha, el tiempo es el factor más crítico.



[Image of the NIST incident response life cycle]


### Operaciones de Monitoreo Diarios
Un administrador debe ejecutar revisiones periódicas mediante auditorías automatizadas:

=== "Escaneo de Red"
    ```bash
    # Buscar servicios vulnerables en la red local
    nmap -sV --script=vuln 192.168.1.0/24
    ```
=== "Auditoría de Logs"
    ```bash
    # Buscar intentos de inicio de sesión fallidos
    grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c
    ```

### Protocolo de Aislamiento
Si un host está infectado:
1.  Desconecte el cable de red (no apague el equipo para preservar la memoria RAM).
2.  Tome un volcado de memoria para análisis forense.
3.  Identifique el vector de entrada (Logs).
