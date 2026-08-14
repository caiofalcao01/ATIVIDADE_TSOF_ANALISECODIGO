# 🐛 Fundamentos de Teste de Software: Caça aos Bugs

Este repositório contém a resolução das atividades práticas da **Aula 1: Fundamentos do Teste de Software, Tipos e Níveis da Pirâmide de QA**.

## 📚 Contexto: Estudo de Caso TechSolutions

A empresa TechSolutions foi contratada pela Universidade Inovação para criar um aplicativo de gestão de eventos acadêmicos (palestras, workshops e emissão de certificados). O objetivo desta atividade é atuar como Analista de Qualidade (QA), analisando o código do módulo de inscrições e encontrando defeitos para evitar falhas no sistema.

## 💻 Código Analisado

```python
# Módulo de Inscrição em Eventos - TechSolutions
# Requisitos do Sistema:
# 1. Alunos com menos de 16 anos NÃO podem se inscrever no evento.
# 2. Se o cupom for "ALUNO10", o desconto deve ser de 10% no valor do ingresso.
# 3. O número de vagas disponíveis não pode ficar negativo.

def validar_inscricao(idade_aluno, vagas_disponiveis):
    # Verifica a idade minima
    if idade_aluno < 16:
        return "Inscrição Negada: Idade mínima é 16 anos."
    
    if vagas_disponiveis <= 0:
        return "Inscrição Negada: Evento lotado."
    
    return "Inscrição Permitida."

def calcular_valor_ingresso(valor_base, cupom):
    if cupom == "ALUNO10":
        valor_final = valor_base - 10  # Aplica o desconto
    else:
        valor_final = valor_base
        
    return valor_final

def realizar_checkout(idade, vagas, valor_base, cupom):
    status = validar_inscricao(idade, vagas)
    if status == "Inscrição Permitida.":
        valor_pago = calcular_valor_ingresso(valor_base, cupom)
        vagas = vagas - 1
        return {
            "sucesso": True,
            "mensagem": "Inscrição realizada!",
            "valor_pago": valor_pago,
            "vagas_restantes": vagas
        }
    else:
        return {
            "sucesso": False,
            "mensagem": status,
            "valor_pago": 0,
            "vagas_restantes": vagas
        }
```

---

## 🛠️ Resolução das Atividades

### Exercício 1: Caça aos Bugs (Análise de Código e Requisitos)

**1. Analise a função `calcular_valor_ingresso(100, "ALUNO10")`. Se o valor do ingresso for R$ 100,00 e o cupom der 10% de desconto, qual deveria ser o valor final? Qual valor o código realmente retornou? Onde está o erro/defeito?**
* **Resposta:** Na linha 13, o cálculo da porcentagem estava incorreto. A operação `valor_base - 10` estava apenas subtraindo o valor base por menos 10. O correto seria: `valor_base - (0.1 * valor_base)`. 
* *Exemplo:* Se o valor do ingresso fosse 200, com o código atual o valor retornaria 190, quando o correto para 10% de desconto seria 180.

**2. A qual tipo de teste essa verificação do cupom pertence: Funcional ou Não Funcional? Justifique.**
* **Resposta:** **Funcional**. Isso seria um erro/defeito de regra de negócio, que resultaria em propaganda enganosa, pois o sistema aplicava R$ 10 de desconto fixo ao invés de 10%. Testes funcionais garantem "o que" o app deve fazer.

**3. Se testarmos apenas a função `validar_inscricao()` isoladamente, qual Nível de Teste estamos executando?**
* **Resposta:** **Unitário**. Refere-se ao teste de funções isoladas no código (geralmente realizado pelos desenvolvedores).

---

### Exercício 2: Classificação de Testes (Caso TechSolutions)

Classificação das situações apresentadas:

* **[NF]** Verificar se o aplicativo carrega a lista de palestras em menos de 2 segundos.
* **[F]** Testar se o botão "Emitir Certificado" gera um PDF com o nome correto do participante.
* **[NF]** Garantir que as senhas dos alunos sejam salvas criptografadas no banco de dados.
* **[NF]** Testar se o aplicativo suporta 5.000 alunos acessando simultaneamente às 19h.
* **[F]** Testar se o filtro de busca por "Workshops de Python" exibe apenas os eventos da área.

> **Legenda:** 
> * **[F]** = Teste Funcional (O que o sistema faz)
> * **[NF]** = Teste Não Funcional (Como o sistema faz - Performance, Segurança, etc.)
