# CPU Reader — Documentação Básica

## Página 2 — Funcionamento e leitura dos dados

### 1. Visão geral

O **CPU Reader** é uma biblioteca escrita em **C99** destinada à leitura de informações da CPU em sistemas Linux.

A biblioteca não mantém uma conexão permanente com o sistema operacional. Cada chamada consulta novamente os arquivos e interfaces disponíveis em `/proc` e `sysfs`, permitindo obter informações atualizadas da CPU.

As principais informações disponibilizadas são:

* modelo do processador;
* frequência;
* flags da CPU;
* quantidade de processadores lógicos;
* threads online;
* processos ativos;
* utilização agregada da CPU;
* temperatura;
* velocidade atual do clock.

### 2. Fontes de informação

A biblioteca utiliza interfaces fornecidas pelo próprio Linux.

#### `/proc/cpuinfo`

É utilizada para obter informações estáticas ou semiestáticas sobre o processador, como:

* modelo da CPU;
* frequência reportada;
* flags;
* processadores lógicos.

O processamento desses dados é realizado no módulo `src/cpu_info.c`.

#### `/proc/stat`

É utilizada para calcular o percentual de utilização da CPU.

O valor de uso não é simplesmente lido de um único campo. A biblioteca realiza duas leituras do estado dos contadores e compara a variação entre elas para determinar o uso no intervalo observado.

#### `/proc/loadavg`

É utilizada para obter a quantidade de processos ativos.

Essa informação é disponibilizada pela função:

```c
int cpu_get_active_processes(void);
```

#### `sysfs`

O `sysfs` é utilizado para obter informações dinâmicas do hardware.

A temperatura é lida quando existe um sensor compatível, enquanto o clock atual é consultado preferencialmente em:

```text
/sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
```

Quando essa interface não está disponível, a biblioteca utiliza como fallback o primeiro valor `cpu MHz` encontrado em `/proc/cpuinfo`.

### 3. Cálculo do uso da CPU

O cálculo de uso é baseado nos contadores apresentados por `/proc/stat`.

Em termos simplificados, a biblioteca executa o seguinte fluxo:

```text
Leitura 1
   ↓
captura dos contadores da CPU
   ↓
intervalo de tempo
   ↓
Leitura 2
   ↓
captura novamente os contadores
   ↓
cálculo da diferença
   ↓
percentual de utilização
```

A função:

```c
float cpu_get_usage(void);
```

retorna normalmente um valor entre `0` e `100`.

Quando não é possível realizar a leitura necessária, o retorno é:

```c
-1.0f
```

Para aplicações que necessitam manter estados independentes de utilização, existe a estrutura:

```c
cpu_usage_context_t
```

e suas funções associadas:

```c
int cpu_usage_context_init(cpu_usage_context_t *context);

float cpu_get_usage_context(cpu_usage_context_t *context);

void cpu_usage_context_cleanup(cpu_usage_context_t *context);
```

Isso permite que diferentes consumidores mantenham seus próprios estados de leitura sem depender de um único contexto global.

### 4. Ciclo de vida da biblioteca

O ciclo básico de utilização da biblioteca pode ser representado da seguinte forma:

```text
cpu_init()
    ↓
consultas à API
    ↓
cpu_get_info()
cpu_get_usage()
cpu_get_temperature()
cpu_get_clock_speed()
cpu_get_active_processes()
    ↓
liberação dos recursos
    ↓
cpu_cleanup()
```

Quando `cpu_get_info()` é utilizada, a estrutura retornada é alocada dinamicamente. A aplicação deve liberar essa memória utilizando:

```c
void cpu_free_info(cpu_info_t *info);
```

Em caso de falha, `cpu_get_info()` retorna `NULL`.

### 5. Tratamento de erros

A biblioteca possui um mecanismo próprio para informar falhas.

Depois de uma operação malsucedida, podem ser consultadas:

```c
cpu_error_t cpu_get_last_error_code(void);

const char *cpu_get_last_error(void);
```

Os códigos previstos incluem:

```c
CPU_ERROR_INVALID_ARGUMENT
CPU_ERROR_FILE_OPEN
CPU_ERROR_PARSE
CPU_ERROR_MEMORY
CPU_ERROR_UNSUPPORTED
```

O estado de erro é global e é limpo após chamadas bem-sucedidas. Atualmente esse mecanismo não é thread-safe.

Uma aplicação deve, portanto, verificar o retorno da função antes de utilizar os dados produzidos.

Exemplo:

```c
cpu_info_t *info = cpu_get_info();

if (info == NULL) {
    fprintf(stderr, "Erro: %s\n", cpu_get_last_error());
    return 1;
}
```

### 6. Redirecionamento das fontes

Para facilitar testes, depuração e desenvolvimento, as fontes de dados podem ser substituídas por meio de variáveis de ambiente.

As variáveis disponíveis são:

```text
CPU_READER_CPUINFO_PATH
CPU_READER_PROC_STAT_PATH
CPU_READER_CPU_TEMP_PATH
CPU_READER_CPU_FREQ_PATH
CPU_READER_LOADAVG_PATH
```

Quando essas variáveis não são definidas, a biblioteca utiliza os caminhos padrão do Linux.

Esse mecanismo permite testar a biblioteca utilizando arquivos controlados, sem depender diretamente dos valores reais do sistema.

### 7. Organização do código

A implementação está separada em módulos com responsabilidades específicas:

```text
include/
└── cpu.h
    API pública

src/
├── cpu.c
│   ciclo de vida e fachada da API
│
├── cpu_info.c
│   leitura e parsing de /proc/cpuinfo
│
└── cpu_usage.c
    leitura de /proc/stat
    e cálculo de utilização

examples/
└── monitor.c
    monitor de terminal baseado em ncurses

tests/
└── test_cpu.c
    testes básicos da API
```

Essa separação reduz o acoplamento entre a interface pública e os mecanismos internos de aquisição de dados. A estrutura oficial do projeto também inclui `Makefile`, `doc/`, `examples/`, `include/`, `src/` e `tests/`.

### 8. Desempenho e portabilidade

O projeto utiliza implementação em C99 e possui uma otimização específica para sistemas `x86_64` compilados com GCC ou Clang.

Nesse cenário, a soma dos contadores de utilização pode utilizar **assembly inline**, existindo também um fallback em C para outras plataformas.

A biblioteca procura manter a implementação simples e de baixo nível, utilizando diretamente as interfaces do sistema operacional em vez de depender de frameworks externos para realizar a coleta básica das informações.

### 9. Próxima etapa

A próxima página da documentação pode detalhar a **API pública função por função**, incluindo:

```text
cpu_init()
cpu_cleanup()
cpu_get_info()
cpu_get_usage()
cpu_get_temperature()
cpu_get_clock_speed()
cpu_get_active_processes()
cpu_free_info()
cpu_get_last_error_code()
cpu_get_last_error()
```

Também pode incluir exemplos completos de código em C para integração da biblioteca em outros projetos.
