# AVA2 - Memória Distribuída e Troca de Mensagens Síncronas com MPI

Projeto desenvolvido para a Atividade Avaliativa 2 (AVA2) da disciplina **Programação de Aplicações de Alto Desempenho** do curso de Engenharia da Computação da Universidade Veiga de Almeida (UVA).

## Sobre o projeto

O repositório reúne duas práticas em **Python** utilizando o padrão **MPI (*Message Passing Interface*)** por meio da biblioteca `mpi4py`, demonstrando o funcionamento de sistemas de memória distribuída e comunicação explícita entre processos:

- **Prática 3 (`pratica3_memoria_distribuida.py`):** particiona um conjunto de inteiros entre múltiplos processos MPI, calcula a soma dos quadrados localmente em cada *rank* e reúne os resultados parciais para validação frente à execução sequencial.
- **Prática 4 (`pratica4_mensagens_sincronas.py`):** implementa uma troca de mensagens ponto a ponto síncrona entre exatamente dois processos (`rank 0` e `rank 1`), evidenciando o bloqueio do envio síncrono (`Ssend`) até o início da recepção correspondente (`Recv`).

## Arquivos e tecnologias utilizadas

| Item | Descrição |
| --- | --- |
| `pratica3_memoria_distribuida.py` | Script MPI com distribuição cíclica, `scatter()` e `gather()` para soma de quadrados. |
| `pratica4_mensagens_sincronas.py` | Script MPI ponto a ponto com `Ssend()`, `Recv()`, tags dedicadas e atraso configurável. |
| `requirements.txt` | Dependências Python do projeto (`mpi4py>=4.0,<5` e `numpy>=1.26`). |
| Runtime MPI (`impi-rt` ou equivalente) | Responsável por inicializar e gerenciar os processos paralelos via `mpiexec`. |

## Operações MPI principais

- **Comunicação coletiva (Prática 3):**
  - `MPI.COMM_WORLD`: comunicador padrão que agrupa todos os processos iniciados.
  - `Barrier()`: sincroniza os processos antes da medição de tempo com `MPI.Wtime()`.
  - `scatter()`: distribui sublistas geradas pelo `rank 0` para cada processo.
  - `gather()`: recolhe no `rank 0` as tuplas `(rank, meus_dados, meu_resultado)`.
- **Comunicação ponto a ponto síncrona (Prática 4):**
  - `Ssend()` / `Recv()`: envio bloqueante síncrono e recepção bloqueante operando diretamente sobre buffers NumPy (`np.int64` / `MPI.INT64_T`).
  - `TAG_PERGUNTA = 101` (`rank 0` $\rightarrow$ `rank 1`) e `TAG_RESPOSTA = 202` (`rank 1` $\rightarrow$ `rank 0`).

## Funcionamento dos códigos

### Prática 3 - Memória distribuída
1. O `rank 0` cria a sequência de `0` até `n - 1` (padrão `12`) e aplica distribuição cíclica (`valores[rank::quantidade_processos]`).
2. `scatter()` envia uma parcela exclusiva a cada *rank*, mantendo espaços de memória isolados.
3. Cada processo calcula a soma local dos quadrados de seus elementos.
4. `gather()` devolve os subtotais ao `rank 0`, que soma as parcelas (total esperado `506` para `--n 12`) e confere o resultado com o cálculo sequencial.

### Prática 4 - Mensagens síncronas
1. O programa valida que exatamente `2` processos foram iniciados (`-n 2`).
2. O `rank 0` tenta enviar um inteiro (`--valor`, padrão `21`) com `Ssend()` e mede o tempo de bloqueio.
3. O `rank 1` aguarda o tempo definido em `--atraso` (padrão `1.0` s) com `time.sleep()` antes de chamar `Recv()`, demonstrando que `Ssend()` só retorna após o pareamento (*handshake*).
4. O `rank 1` calcula $2 \times \text{valor} + 1$ (`43` para o valor padrão) e devolve o resultado ao `rank 0` via `Ssend()`, que valida a resposta recebida.

## Como executar

1. Instale as dependências Python e um *runtime* MPI (exemplo no Windows com Intel MPI):
   ```bash
   python -m pip install -r requirements.txt
   python -m pip install impi-rt
   ```
2. Execute a **Prática 3** (exemplo com 4 processos e 12 elementos):
   ```bash
   mpiexec -n 4 python pratica3_memoria_distribuida.py --n 12
   ```
3. Execute a **Prática 4** (exige exatamente 2 processos):
   ```bash
   mpiexec -n 2 python pratica4_mensagens_sincronas.py --valor 21 --atraso 1.0
   ```

## Autor

- **Caio Ricardo Valadão dos Santos** - Engenharia da Computação (UVA)

## Licença

Este projeto está licenciado sob a [Licença MIT](LICENSE).
