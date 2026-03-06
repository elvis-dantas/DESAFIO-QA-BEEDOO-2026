# DESAFIO-QA-BEEDOO-2026

# Análise da Aplicação

## Objetivo da aplicação

A aplicação tem como objetivo permitir o gerenciamento de cursos, possibilitando que usuários cadastrem novos cursos e visualizem os cursos disponíveis no sistema.

## Principais fluxos disponíveis

- **Cadastro de curso** – o usuário preenche um formulário com os dados do curso e envia para salvar no sistema.
- **Listagem de cursos** – o sistema exibe todos os cursos cadastrados para consulta.
- **Validação de formulário** – o sistema verifica se os campos obrigatórios foram preenchidos corretamente antes de permitir o cadastro.

## Pontos mais críticos para teste

- **Validação de campos** (campos obrigatórios, limites de caracteres e dados inválidos).
- **Fluxo de cadastro de cursos**, garantindo que o curso seja salvo corretamente e sem duplicidades.
- **Exibição da listagem de cursos**, verificando se os dados aparecem corretamente e se o sistema trata casos sem cursos cadastrados.
- **Tratamento de erros**, como falhas no envio do formulário ou problemas de comunicação com o servidor.
