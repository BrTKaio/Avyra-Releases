# AVYRA

Seu companion de voo para o Microsoft Flight Simulator 2024: encontra voos, mostra o táxi no mapa, acompanha o checklist, prepara treinos de pouso e grava replays.

**Situação: Alpha.** O AVYRA está em testes e pode ter falhas. Use só no simulador, nunca para voo real.

## Baixar

A versão atual é a [0.28 Alpha](https://github.com/BrTKaio/Avyra-Releases/releases/tag/v0.28.0). Baixe o `AVYRA-Setup.exe` em [Releases](https://github.com/BrTKaio/Avyra-Releases/releases).

Depois de instalado, o AVYRA procura, baixa e instala as próximas versões sozinho, sempre com a sua confirmação. Também volta à versão anterior.

O instalador ainda não tem assinatura digital, então o Windows pode mostrar um aviso do SmartScreen. Para conferir o arquivo, compare o SHA-256 dele com o `SHA256SUMS.txt` da mesma versão:

```
certutil -hashfile AVYRA-Setup.exe SHA256
```

## Requisitos

- Windows 10 (1809) ou 11, de 64 bits
- Microsoft Flight Simulator 2024, para os recursos ligados ao simulador

## Sobre este repositório

Guarda só os instaladores e as notas de cada versão. O código-fonte não fica aqui.

## Créditos

Rotas regulares: [airline-route-data](https://github.com/Jonty/airline-route-data), de Jonty Wareing, sem vínculo com o AVYRA. Plantas, rede de táxi e silhuetas são GPL, com a fonte em [Avyra-Dados](https://github.com/BrTKaio/Avyra-Dados). A lista completa está no aplicativo, em Configurações, Sobre.

© 2026-2027 Kaio Ferraz. Todos os direitos reservados. O AVYRA não tem vínculo com a Microsoft, a Asobo ou os criadores das aeronaves.
