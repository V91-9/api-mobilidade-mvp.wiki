**2.1 Histórias do Projeto**

Os requisitos funcionais do sistema foram definidos por meio de histórias de usuário, que descrevem funcionalidades do sistema a partir da perspectiva do usuário final.

As histórias foram organizadas ao longo das sprints do projeto, permitindo que o desenvolvimento fosse realizado de forma incremental, seguindo princípios de metodologias ágeis como o Scrum.

Abaixo estão listadas as histórias levantadas para o sistema de mobilidade.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c0ed099c-7fff-7caf-2e82-64f28e1a0080"><div dir="ltr" style="margin-left:0pt;" align="left">
ID | História de Usuário | Status
-- | -- | --
SCRUM - 1 | Ajustes iniciais do projeto | Entregue
SCRUM - 11 | Como usuário, gostaria de acompanhar o trajeto da corrida em tempo real, para saber quanto tempo falta para chegar ao destino. | Não entregue
SCRUM - 9 | Como usuário, gostaria de saber o valor estimado da corrida antes de solicitar, para decidir se desejo continuar. | Entregue
SCRUM - 8 | Como usuário, gostaria de calcular a rota até meu destino, para planejar meu trajeto com antecedência. | Entregue
SCRUM - 10 | Como usuário, gostaria de solicitar uma corrida pelo aplicativo, para me deslocar até o destino desejado. | Entregue
SCRUM - 12 | Como usuário, gostaria de me cadastrar no aplicativo, para poder utilizar os serviços disponíveis. | Entregue
SCRUM - 13 | Como usuário, gostaria de realizar login no aplicativo, para acessar minha conta com segurança. | Entregue
SCRUM - 14 | Como usuário, gostaria de visualizar meu histórico de corridas, para acompanhar meus deslocamentos anteriores. | Entregue
SCRUM - 6 | Como usuário, gostaria de saber a estimativa de tempo que um carro vai levar para chegar, para me programar para a saída. | Entregue
SCRUM - 7 | Como usuário, gostaria de visualizar os transportes disponíveis próximos à minha localização, para escolher a melhor opção de deslocamento. | Entregue
SCRUM - 17 | Como usuário, gostaria de definir meu local de embarque manualmente, para corrigir caso o GPS esteja incorreto. | Em desenvolvimento
SCRUM - 19 | Como usuário, gostaria de ver informações do motorista antes da corrida, para me sentir mais seguro. | Entregue
SCRUM - 20 | Como usuário, gostaria de cancelar uma corrida solicitada, para ter flexibilidade caso mude de ideia. | Entregue
SCRUM - 21 | Como usuário, gostaria de avaliar o motorista após a corrida, para contribuir com a qualidade do serviço. | Entregue
SCRUM - 22 | Como usuário, gostaria de escolher a forma de pagamento, para pagar da forma que for mais conveniente. | Entregue
SCRUM - 23 | Como usuário, gostaria de visualizar o resumo da corrida antes de confirmar, para revisar as informações. | Entregue
SCRUM - 27 | Como usuário, gostaria de visualizar o tempo médio de chegada dos carros na minha região, para planejar melhor meus horários. | Em desenvolvimento

</div></b><!--EndFragment-->
</body>
</html>


**2._2 Requisitos Não Funcionais**_

 Além dos requisitos funcionais representados pelas histórias de usuário, também foram definidos requisitos não funcionais, que descrevem características de qualidade que o sistema deve possuir.

**Desempenho**
O sistema deve responder às requisições da API em tempo adequado, garantindo que os usuários consigam solicitar e acompanhar corridas sem atrasos significativos.

**Escalabilidade**
A arquitetura da aplicação deve permitir a expansão futura do sistema, possibilitando o suporte a um número maior de usuários e corridas simultâneas.

**Segurança**
O sistema deve garantir que apenas usuários autenticados possam acessar determinadas funcionalidades, como solicitação de corridas e visualização de histórico.

**Manutenibilidade**
O código foi organizado em camadas (Controller, Service e Repository), permitindo que futuras alterações ou melhorias sejam realizadas com menor impacto em outras partes do sistema.

**Disponibilidade**
A aplicação deve estar disponível para uso sempre que o servidor estiver em execução, garantindo que os usuários possam acessar o sistema sempre que necessário.
