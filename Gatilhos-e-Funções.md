Criamos duas tabelas auxiliares com o intuito de armazenar informações de inserção e/ou atualização nas tabelas passagem e assento, as quais são alteradas constantemente em nosso sistema. Desse modo, temos controle sobre as mudanças nessas tabelas e não precisamos ficar percorrendo todos os dados armazenados nas mesmas.

## Assento Auditoria

* Tabela assento auditoria

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/criar_assento.PNG)

* Função

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/function_assento.PNG)

* Trigger

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/trigger_assento.PNG)

* Exemplo

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/tabela_assento_auditoria.PNG)

## Passagem Auditoria

* Tabela passagem auditoria

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/criar_passagem.PNG)

* Função

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/function_passagem.PNG)

* Trigger

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/trigger_passagem.PNG)

* Exemplo

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/tabela_passagem_auditoria.PNG)

## Função de Inserir Assentos

Além disso, criamos uma função para inserir os assentos em nosso banco de dados de forma automatizada, pois como são muitos assentos e para cada voo teria que ser feito o cadastro manualmente, optamos por fazer uma procedure para tornar o processo mais rápido.

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/inserir_assento_1.PNG)

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/inserir_assento_2.PNG)

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/inserir_assento_3.PNG)
