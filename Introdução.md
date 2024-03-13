O objetivo desta especificação é definir com clareza e precisão as funcionalidades e restrições que terá o sistema a ser desenvolvido, o STACI (Sistema de Transporte Aéreo de Cargas Industriais), e é direcionado à equipe de desenvolvimento de software. Este documento será utilizado e verificado por todas as pessoas envolvidas na elaboração deste sistema, por isso está sujeito a modificações durante sua elaboração até a obtenção de sua aprovação. Assim que isso acontecer, o documento servirá de base para a equipe de desenvolvimento construir o sistema.
O sistema a ser construído tem como objetivo melhorar a forma como o sistema é operado atualmente e aumentar a quantidade de benefícios obtidos com ele. Desta forma, o sistema visa controlar todas as operações desenvolvidas pela transportadora de modo a controlar registros de aviões como datas e horários de voos, cargas suportadas, fabricantes, manutenções; dados sobre empregados e equipes de manutenções; e informações sobre pilotos e modelos de aviões autorizados e dentre outros serviços e regras de negócio necessários da GoAir.


## requisitos funcionais

| Código| Requisito| **Prioridade**|
| ----------- | ----------- |  ---------- | 
| RF01| O sistema deve permitir o cadastro de aviões| (X) Essencial (   ) Desejável (   ) Opcional |
| RF02| O sistema deve permitir o cadastro de voos.|(X) Essencial (   ) Desejável (   ) Opcional  |
| RF03| O sistema deve permitir o cadastro de fabricante.|  (X) Essencial (   ) Desejável (   ) Opcional|
| RF04| O sistema deve permitir o cadastro de manutenção.| (X) Essencial (   ) Desejável (   ) Opcional |
| RF05| O sistema deve permitir a listagem de aviões|(X) Essencial (   ) Desejável (   ) Opcional  |



## Requisitos não funcionais


| Requisitos| Descrição|
| ----------- | ----------- |
| SGBD| MySQL, versão 8.0 ou superior.|
| Linguagem de programação| Linguagem Java.|



## Requisitos não funcionais

| Código| Requisito| Descrição|
| ----------- | ----------- | ----------- |
| RN01| Manutenção única|A manutenção de um avião pode ser realizada somente por uma equipe de cada vez. |
| RN02| Carga máxima|Os aviões de carga somente realizarão os voos quando possuírem a quantidade de carga para transporte igual a sua carga máxima. |