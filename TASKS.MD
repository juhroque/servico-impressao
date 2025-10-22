
#### **Tarefa 2: Implementar Relógio de Lamport**
**Objetivo:** Criar um relógio lógico que seja seguro para uso concorrente (*thread-safe*).
* **Ação 2.1:** Criar uma classe `LamportClock.java`.
* **Ação 2.2:** Usar `java.util.concurrent.atomic.AtomicLong` para o valor do relógio. Isso é crítico para *thread safety*, já que seu cliente será um servidor e um cliente ao mesmo tempo.
* **Ação 2.3:** Implementar um método `tick()`. Ele deve incrementar atomicamente o `AtomicLong` e retornar o *novo* valor.
* **Ação 2.4:** Implementar um método `update(long receivedTimestamp)`. Este método deve realizar atomicamente a lógica `max(relogio_local, timestamp_recebido) + 1`.
* **Ação 2.5:** Esta classe será um *componente* usado pelo cliente (na Tarefa 4), não um programa independente.

---

#### **Tarefa 3: Implementar Servidor de Impressão "Burro"**
**Objetivo:** Criar o servidor simples e independente que só sabe como imprimir.
* **Ação 3.1:** Criar `PrinterServer.java` com um método `main`. Este método irá construir e iniciar um `io.grpc.Server` na porta `50051`.
* **Ação 3.2:** Criar `PrinterServiceImpl.java` que estende `PrintingServiceImplBase` (a classe gerada pelo gRPC na Tarefa 1).
* **Ação 3.3:** Sobrescrever (Override) o método `sendToPrinter`.
* **Ação 3.4:** Dentro do `sendToPrinter`:
    1.  Obter os detalhes da requisição (ID do cliente, mensagem, timestamp).
    2.  Imprimir a mensagem formatada no console (ex: `[TS: %d] CLIENTE %d: ...`).
    3.  Usar `Thread.sleep()` para simular o atraso (delay) de 2-3 segundos.
    4.  Construir um `PrintResponse` e enviá-lo de volta usando `responseObserver.onNext()` e `responseObserver.onCompleted()`.

---

#### **Tarefa 4: Implementar Estrutura do Cliente "Inteligente"**
**Objetivo:** Construir a classe principal do cliente que pode *tanto* enviar quanto receber RPCs. Esta é a tarefa mais complexa.
* **Ação 4.1:** Criar `PrintingClient.java` com um método `main`.
* **Ação 4.2:** **Processar argumentos de linha de comando** (`--id`, `--port`, `--clients`) para obter o ID do cliente, sua *própria* porta de servidor, e os endereços de seus pares.
* **Ação 4.3:** **Instanciar seus componentes:**
    1.  Uma instância de `LamportClock`.
    2.  A lógica de Ricart-Agrawala (da Tarefa 5).
* **Ação 4.4 (Papel de Cliente):** Criar objetos `ManagedChannel` e `stub` para:
    1.  O **Servidor de Impressão** (um `PrintingServiceStub`).
    2.  **Todos os outros clientes** (uma lista de `MutualExclusionServiceStub`).
* **Ação 4.5 (Papel de Servidor):** Em uma **nova thread**, construir e iniciar um `io.grpc.Server` na *própria* porta do cliente (ex: 50052). Este servidor usará o `MutualExclusionServiceImpl` que você criará na Tarefa 5.
* **Ação 4.6:** Iniciar um loop que gera requisições de impressão automaticamente a cada poucos segundos (conforme exigido pelo trabalho).

---

#### **Tarefa 5: Implementar Ricart-Agrawala (A Lógica do Algoritmo)**
**Objetivo:** Implementar a máquina de estados central e os *handlers* de RPC para exclusão mútua.
* **Ação 5.1:** Criar um `enum MutexState { RELEASED, WANTED, HELD }`. (Liberado, Desejado, Detido)
* **Ação 5.2:** Criar `MutualExclusionServiceImpl.java` que estende `MutualExclusionServiceImplBase`. Esta é a *lógica de servidor* para o cliente.
* **Ação 5.3:** Implementar o método RPC **`requestAccess`**. Esta é a lógica da "Fase de Resposta":
    1.  Dar um `tick()` no relógio Lamport local.
    2.  Verificar o `MutexState` atual do cliente e o timestamp recebido.
    3.  Se estiver `HELD`, ou se estiver `WANTED` com um timestamp menor, você deve *adiar* a resposta (adicionar o `responseObserver` a uma fila).
    4.  Caso contrário, responder imediatamente com "acesso concedido".
* **Ação 5.4:** Implementar o método RPC **`releaseAccess`**. Este é mais simples: apenas anote que o par liberou o recurso e verifique sua fila de respostas adiadas.

---

#### **Tarefa 6: Integrar Impressão com Exclusão Mútua**
**Objetivo:** Conectar o algoritmo (Tarefa 5) à impressora (Tarefa 3) usando a estrutura do cliente (Tarefa 4).
* **Ação 6.1:** Criar a função principal "requisitar-para-imprimir" no seu `PrintingClient`. Esta é a "Fase de Requisição".
* **Ação 6.2:** Dentro desta função:
    1.  Definir o estado para `WANTED`.
    2.  Dar um `tick()` no relógio Lamport e armazenar o timestamp desta requisição.
    3.  Transmitir (broadcast) o `AccessRequest` (usando os stubs dos pares) para todos os outros clientes.
* **Ação 6.3:** Esperar por todas as respostas. (Um `java.util.concurrent.CountDownLatch` é perfeito para isso).
* **Ação 6.4:** Assim que todas as respostas forem recebidas (latch chegar a 0):
    1.  Definir o estado para `HELD`.
    2.  Chamar `sendToPrinter` no **stub do servidor de impressão**.
    3.  Esperar pelo `PrintResponse`.
* **Ação 6.5:** Após a impressão terminar:
    1.  Definir o estado para `RELEASED`.
    2.  Transmitir `ReleaseAccess` para todos os outros clientes.
    3.  Processar quaisquer requisições adiadas na sua fila (da Tarefa 5.3).

---

#### **Tarefa 7: Adicionar Exibição de Status e Monitoramento**
**Objetivo:** Mostrar o que o cliente está fazendo em tempo real.
* **Ação 7.1:** Adicionar `System.out.println` detalhados (ou usar um logger simples como SLF4J) em cada passo chave.
* **Logs de Exemplo:**
    * `[Cliente 1, TS: 5, Estado: WANTED] Requisitando acesso...`
    * `[Cliente 1, TS: 8, Estado: HELD] Acesso concedido. Enviando para impressora.`
    * `[Cliente 1, TS: 10, Estado: RELEASED] Impressão completa. Liberando recurso.`
    * `[Cliente 1, TS: 12] Recebida requisição do Cliente 2 (TS: 11). Respondendo.`
    * `[Cliente 1, TS: 15] Recebida requisição do Cliente 3 (TS: 16). Adiando resposta.`

---

#### **Tarefa 8: Implementar Tratamento de Erros**
**Objetivo:** Tornar o sistema robusto.
* **Ação 8.1:** Envolver todas as chamadas RPC (ex: `requestAccess`, `sendToPrinter`) em `try-catch (StatusRuntimeException e)`.
* **Ação 8.2:** Decidir como lidar com um cliente que não responde (ex: assumir que está fora do ar e conceder permissão, ou removê-lo da lista de pares).
* **Ação 8.3:** Adicionar um **Shutdown Hook** (`Runtime.getRuntime().addShutdownHook(...)`) ao seu cliente e servidor para encerrar graciosamente os canais gRPC.

---

#### **Tarefa 9: Criar Scripts de Inicialização e Documentação**
**Objetivo:** Tornar o sistema fácil de executar e entregar.
* **Ação 9.1:** Configurar seu `pom.xml` ou `build.gradle` para construir um "uber-jar" (um único arquivo `.jar` com todas as dependências, geralmente usando o `maven-shade-plugin` ou `maven-assembly-plugin`).
* **Ação 9.2:** Escrever os scripts `start_server.sh` (ou `.bat`) e `start_client.sh` como mostrado no enunciado. Eles serão apenas comandos `java -jar ...` com os argumentos corretos.
* **Ação 9.3:** Escrever seu relatório técnico final e o `README.md`.