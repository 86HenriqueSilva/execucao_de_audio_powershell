# Avisos sonoros do hospital

Script em PowerShell que toca os avisos certos, na hora certa, e registra tudo. Criei para a unidade hospitalar onde trabalho.

**[Rodar um dia inteiro no navegador](https://86henriquesilva.github.io/historia.html#avisos)**, em uma simulação com a mesma regra.

## O que ele faz

| Tipo de aviso | Quando toca | Regra |
| --- | --- | --- |
| Ouvidoria | 7 horários fixos, de segunda a sexta | Uma vez por horário |
| Setores (B1 a B6) | 11h, 15h, 15h30, 16h30 e 17h30 | Três vezes cada |
| Rodada da noite | 20h30 | Cinco áudios alternados, três rodadas |
| Orientações (A1 a A6) | Entre 7h30 e 22h | 20 por dia, sorteados sem repetir demais nenhum |

Horário fixo tem prioridade sobre o sorteio. Cada execução grava dia, hora, usuário e áudio, o que serve de evidência em auditoria.

## Como o sorteio fica equilibrado

O sorteio só considera os áudios que ainda não chegaram ao teto do dia, que é 20 dividido por 6, arredondado para cima. Assim, nenhum aviso domina e nenhum é esquecido.

```powershell
$teto = [math]::Ceiling($totalExecucoesAleatoriasDia / $audiosAleatorios.Count)
$disponiveis = $audiosAleatorios | Where-Object { $contagemExecucoesAleatorias[$_] -lt $teto }
$audioEscolhido = Get-Random -InputObject $disponiveis
```

## Como usar

Precisa de Windows com PowerShell. Os áudios não acompanham o repositório.

1. Crie a pasta `C:\execucao de audio` e coloque nela os arquivos `.mp3`.
2. Ajuste os nomes e horários no começo do script.
3. Execute:

```powershell
.\avisos_sonoros.ps1
```

Para rodar sempre, crie uma tarefa no Agendador do Windows com início junto com o sistema. Os registros ficam em `C:\execucao de audio\logs`, um arquivo por dia.

## Limites

- A agenda está no próprio script. O próximo passo é movê-la para um arquivo de configuração.
- Enquanto um áudio toca, o script espera. Um aviso muito longo pode atrasar o seguinte.

## Autor

Henrique Silva | [Site](https://86henriquesilva.github.io) | [LinkedIn](https://www.linkedin.com/in/henriquesilvatech/)

Licença MIT.
