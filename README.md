# ginkgo-pyre
IA de social media, calendário automático, copywriting e criação visual.

## API privada

Use o projeto Supabase exclusivo do Pyre e confirme que está ativo. Injete
SUPABASE_URL, SUPABASE_SERVICE_KEY e CREATIVE_DB_URL no ambiente do serviço.
Execute `docker compose up -d --build --wait` e verifique
`curl -fsS http://127.0.0.1:3101/health`. Esse teste verifica o processo.
Valide separadamente o banco e os provedores. O Compose cria rede própria
e não inicia o AI Stack. O ComfyUI local via PowerShell fica fora deste deploy.

Reserve `pyre-api.ginkgoaisystems.com` em DNS privado com TLS e acesso
por VPN. Mantenha a porta no loopback. O app ainda usa IDs temporários.
Não abra a API na internet. Para testes em celular físico, configure
EXPO_PUBLIC_DEV_API_URL no Expo. Nunca inclua chaves de serviço no app.
Para parar apenas o Pyre, execute `docker compose down` neste diretório.

## Produto público

`https://pyre.ginkgoaisystems.com` é o endereço da futura interface web
do produto. O repositório contém o aplicativo móvel e a API. Só vincule
o host público a uma interface web pronta, em deploy independente.
Não aponte o host público para o Compose nem para `pyre-api`.
O gateway `api.ginkgoaisystems.com` exige autenticação e autorização
antes de encaminhar qualquer operação ao Pyre.
