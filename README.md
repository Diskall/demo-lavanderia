# Diskall Lavanderia: protótipo

Protótipo clicável do módulo de ordem de serviço do Diskall para lavanderias, para demonstração comercial.

- Os dados são fictícios e ficam só no navegador de quem abre (localStorage). Nada é enviado a servidor.
- Os botões do WhatsApp abrem o `wa.me` com a mensagem pronta; quem envia é a pessoa.
- `coleta/` é a página pública de pedido de coleta. O pedido vai para o WhatsApp da lavanderia (cadastrado em
  Ajustes) com um link que, aberto no app, coloca o pedido na aba Coletas. Os dados do pedido ficam depois do `#` do
  link, então não chegam ao servidor.
- O CEP é consultado no ViaCEP (com a BrasilAPI de reserva) para preencher o endereço.

Não é o produto: o módulo de verdade, se for feito, entra no Diskall pelo processo normal.
