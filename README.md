# SIGA — Sistema de Gestão Acadêmica Simplificado

## 1. O que é?

Projeto Integrador de Técnicas de Programação II (TP2), do CST em Desenvolvimento de Software Multiplataforma da Fatec de Porto Ferreira. O SIGA é um projeto em Java que foi desenvolvido aos poucos, nas atividades de cada aula.

## 2. Para que serve?

O projeto simula partes de um sistema acadêmico, como cadastro de alunos, matrícula, relatórios e emissão de documentos. Cada aula tem um exemplo no console para mostrar como o conteúdo daquela aula foi usado.

## 3. Como executar?

Instale o Git e um JDK 17 ou superior. Confira se `java`, `javac` e `javadoc` estão no PATH. No Git Bash, execute:

```bash
git clone https://github.com/CayoVitor/Tecnicas-de-Programacao-II.git
cd Tecnicas-de-Programacao-II
javac --release 17 -encoding UTF-8 -d build/Aula-13 Aula-13/src/siga/*.java
java -cp build/Aula-13 siga.Main
```

Na Aula 13, o programa emite três documentos para um aluno regular. Quando tenta emitir os mesmos documentos para um aluno irregular, aparece uma mensagem de erro. O exemplo também mostra o que acontece ao tentar confirmar uma matrícula já cancelada.

Para rodar os outros exemplos, use os comandos abaixo na raiz do projeto. Cada aula é compilada em uma pasta diferente porque algumas classes têm o mesmo nome, como `siga.Main` e `siga.Aluno`.

```bash
for aula in Aula-08 Aula-10 Aula-11 Aula-12 Aula-13; do
  javac --release 17 -encoding UTF-8 -d "build/$aula" "$aula"/src/siga/*.java || break
  java -cp "build/$aula" siga.Main || break
done
```

Para gerar o Javadoc e verificar se há erros nos comentários, rode estes comandos na raiz do projeto.

```bash
for pasta in */src/siga; do
  aula=${pasta%/src/siga}
  javadoc -quiet -encoding UTF-8 -charset UTF-8 -Xdoclint:all,-missing -Werror \
    -d "build/javadoc/$aula" "$pasta"/*.java || break
done
```

Abra `build/javadoc/Aula-13/index.html` para consultar o contrato de emissão de documentos e as transições de matrícula.

## 4. O que já funciona?

| Atividade | O que demonstra |
| --- | --- |
| Aulas 2 e 3 | Modelo de alunos, turmas e matrículas. Na Aula 3, o cálculo de mensalidade e a gravação usam interfaces. |
| [Aula 4](Aula-04/Modelagem-UML-SIGA.md) | Diagramas UML de classes e sequência. |
| Aulas 5 e 6 | Criação de painéis por perfil e simulação de acesso a dados. |
| Aulas 7 e 8 | Acesso a dados de alunos por DAO e cadastro com validação de nome, matrícula e média. |
| [Aula 10](Aula-10) | Importação da secretaria simulada, relatório de situação e fluxo de matrícula com validação de CPF e vagas. |
| [Aula 11](Aula-11) | Relatórios decorados e soma da carga horária de disciplinas e módulos. |
| [Aula 12](Aula-12) | Descontos por perfil e publicação de eventos após gravar a matrícula em memória. |
| [Aula 13](Aula-13) | Emissão de documentos de alunos regulares e regras de mudança de situação da matrícula. |

### Quais mudanças de situação uma matrícula aceita na Aula 13?

```mermaid
stateDiagram-v2
    [*] --> PRE_MATRICULADA
    PRE_MATRICULADA --> CONFIRMADA: confirmar
    PRE_MATRICULADA --> CANCELADA: cancelar
    CONFIRMADA --> TRANCADA: trancar
    CONFIRMADA --> CANCELADA: cancelar
    CONFIRMADA --> CONCLUIDA: concluir
    TRANCADA --> CONFIRMADA: confirmar
    TRANCADA --> CANCELADA: cancelar
    CANCELADA --> [*]
    CONCLUIDA --> [*]
```

- [ADR-001 — Acesso a alunos por DAO](docs/adr/ADR-001.md)
- [ADR-002 — Transições controladas pelo estado da matrícula](docs/adr/ADR-002.md)

## 5. O que falta e quais são as limitações?

- Os cadastros e registros em memória se perdem ao encerrar o processo. A integração com a secretaria e as notificações de e-mail são simuladas.
- Na Aula 10, o CPF passa se houver 11 dígitos após remover os demais caracteres. A implementação não verifica os dígitos verificadores.
- Na Aula 13, os documentos são textos exibidos no console. O rodapé pode mencionar assinatura digital, mas o programa não assina o documento criptograficamente.
- Cada aula roda separadamente. Ainda falta juntar cadastro, matrícula, relatórios e documentos em um único sistema.
- As demonstrações no console fornecem evidência de execução nas [Aulas 11](Aula-11/Evidencia-de-execucao.txt), [12](Aula-12/Evidencia-de-execucao.txt) e [13](Aula-13/Evidencia-de-execucao.txt). Os testes automatizados da Aula 14 não constam neste repositório.

## Registro da Aula 17

No commit **7901ca62e1dc0923c61afda7653100ec6fac7167** entraram os arquivos Java das aulas e a documentação do projeto. Ao todo, foram **52 arquivos**.

Os exemplos em Java vieram das atividades anteriores. Os comandos foram conferidos com o JDK 17 em uma cópia separada do projeto. Os exemplos rodaram e o Javadoc foi gerado sem erros.
