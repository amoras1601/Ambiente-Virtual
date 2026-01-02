# Ambientes Virtuais

## O que é um Ambiente Virtual?

Um ambiente virtual em Python é um espaço isolado onde você pode instalar pacotes e dependências específicas para um projeto, sem interferir no ambiente global do Python instalado no seu sistema. Isso evita conflitos entre versões de bibliotecas em diferentes projetos.

## Importância dos Ambientes Virtuais

- **Isolamento**: Permite que cada projeto tenha suas próprias dependências, evitando problemas de compatibilidade.
- **Reprodutibilidade**: Facilita compartilhar o projeto com outros, pois todos podem recriar o mesmo ambiente.
- **Organização**: Mantém o sistema limpo e organizado, separando o que é global do que é específico do projeto.
- **Segurança**: Evita instalar pacotes desnecessários ou conflitantes no Python global.

## Como Criar e Gerenciar um Ambiente Virtual

### Criar um Novo Ambiente Virtual

Para criar um ambiente virtual, use o comando `venv` do Python. O nome comum é `venv`, mas você pode escolher outro.

```bash
# Criar um novo ambiente virtual
python -m venv ./venv

# Criar o ambiente virtual (Mac/Linux, se python3 for o comando)
python3 -m venv ./venv
```

### Ativar o Ambiente Virtual

Após criar, ative o ambiente para começar a usá-lo.

```bash
# Ativar o ambiente virtual (Mac/Linux)
source nome_do_ambiente/bin/activate

# Ativar o ambiente virtual (Windows)
.\nome_do_ambiente\Scripts\activate
```

Quando ativado, o prompt do terminal mostrará o nome do ambiente entre parênteses, como `(venv)`.

### Desativar o Ambiente Virtual

Para sair do ambiente virtual e voltar ao global:

```bash
# Desativar o ambiente virtual
deactivate
```

## O que é um requirements.txt?

O `requirements.txt` é um arquivo de texto que lista todas as dependências (pacotes Python) necessárias para o projeto, incluindo suas versões. Ele é usado para instalar automaticamente todas as bibliotecas com o comando `pip install -r requirements.txt`.

## Por que é Altamente Recomendado Criar um requirements.txt?

- **Reprodutibilidade**: Permite que qualquer pessoa (ou você mesmo em outro computador) recrie exatamente o mesmo ambiente de desenvolvimento.
- **Controle de Versões**: Especifica versões exatas, evitando que atualizações automáticas quebrem o código.
- **Facilidade de Compartilhamento**: Ao compartilhar o projeto (ex.: no GitHub), outros podem instalar tudo rapidamente.
- **Boas Práticas**: É um padrão na comunidade Python, facilitando manutenção e colaboração.

Para gerar um `requirements.txt` com os pacotes instalados no ambiente atual:

```bash
pip freeze > requirements.txt
```

Para instalar as dependências listadas:

```bash
pip install -r requirements.txt
```

Certifique-se de ativar o ambiente virtual antes de instalar pacotes!