# El-Ciclo-de-Vida-en-el-8086-16-bits-
El Ciclo de Vida en el 8086 (16 bits)
MOV AX, 0000h     ; Limpiar acumulador (Resultado)
MOV CX, 0003h     ; Multiplicador (Contador de ciclos)
MOV BX, 0002h     ; Multiplicando (Valor a sumar)

sumar:
ADD AX, BX        ; AX = AX + BX
JC overflow       ; Si el resultado supera FFFFh, salta (CF=1)
DEC CX            ; CX = CX - 1
JNZ sumar         ; Repetir mientras CX != 0
HLT               ; Termina normalmente

overflow:
MOV DX, 0001h     ; Indicador de error (puede ser cualquier valor)
HLT               ; Detener por desbordamiento
