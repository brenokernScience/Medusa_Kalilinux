# Brute Force e Password Spraying com Medusa no Kali Linux

Anotações práticas do desafio da DIO sobre enumeração e testes de login em ambiente de laboratório.

## Cenário do laboratório
* Kali Linux rodando na VM
* Alvo: Metasploitable 2 / DVWA no IP `192.168.50.10`
* Rede interna isolada (host-only) para testar sem sair da rede local

## Enumeração SMB antes dos testes
Antes de sair testando senha, rodei o `enum4linux` contra o IP do alvo e salvei a saída num arquivo de texto para consultar depois:

```bash
enum4linux -a 192.168.50.10 | tee enum4_output.txt
