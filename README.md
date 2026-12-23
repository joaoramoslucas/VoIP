# VoIP Mobile

Aplicação experimental de telefonia IP com React Native e TypeScript, voltada à integração do protocolo SIP com código nativo Android.

**Status:** em desenvolvimento. A tela de diagnóstico é o fluxo ativo. Durante o desenvolvimento, o autor relata ter validado chamadas de saída e recebimento de chamadas com o aplicativo aberto, em foreground e encerrado. Esses cenários não foram reexecutados nesta revisão.

## Funcionalidades

A tela SIP Debug oferece:

- Configuração de domínio SIP, usuário/ramal e senha.
- Seleção de transporte UDP, TCP ou TLS.
- Solicitação de permissão de microfone no Android.
- Ações de registro, desregistro, discagem e encerramento.
- Logs de inicialização, registro, chamadas e notificações de chamadas recebidas.

O cliente TypeScript também expõe métodos de controle de microfone e viva-voz. A implementação nativa e o funcionamento desses controles ainda precisam ser validados.

## Tecnologias

| Tecnologia | Versão |
| --- | --- |
| React Native | 0.84.1 |
| React | 19.2.3 |
| TypeScript | 5.8.3 |
| React Navigation | 7.x |
| Linphone SDK Android | 5.3.77 |

O projeto utiliza React Native CLI, Gradle, Kotlin, Jest, ESLint e Prettier.

## Arquitetura

- `src/app/`: inicialização e navegação.
- `src/screens/`: diagnóstico SIP e telas de login, discagem e chamada.
- `src/voip/`: cliente SIP e eventos tipados.
- `src/services/sip/`: contratos e serviços de integração nativa.
- `src/state/sip/`: gerenciamento de estado SIP.
- `src/theme/`: cores e espaçamentos.
- `android/` e `ios/`: projetos nativos.

O fluxo ativo utiliza `AppRoot → SipDebugScreen → SipClient → NativeModules.SipNative`. Os eventos retornam à interface por meio de `NativeEventEmitter`.

## Como executar no Android

Pré-requisitos: Node.js 22.11 ou superior, ambiente Android configurado conforme a [documentação do React Native](https://reactnative.dev/docs/set-up-your-environment), dispositivo ou emulador e uma conta SIP de teste.

```bash
git clone https://github.com/joaoramoslucas/VoIP.git
cd VoIP
npm install
npm start
```

Em outro terminal:

```bash
npm run android
```

Na tela SIP Debug, informe as credenciais de teste, selecione o transporte, solicite a permissão do microfone e registre a conta. Após confirmar o registro nos logs, informe um destino SIP válido e tente iniciar a chamada.

Não publique credenciais reais no repositório.

## Qualidade de código

```bash
npm run lint
npm test
```

Os comandos estão configurados no projeto; os resultados dos testes não foram validados nesta revisão.

## Limitações e próximos passos

- Revalidar registro, chamadas e áudio, incluindo recebimento com o aplicativo encerrado, em um servidor SIP de teste.
- Unificar as interfaces nativas `SipNative` e `SipNativeModule`.
- Integrar o fluxo de navegação de login, discagem e chamada à inicialização.
- Validar atendimento, recusa e controles de áudio no código nativo.
- Implementar ou validar a integração SIP no iOS; o Podfile atual não declara Linphone.
- Configurar assinatura Android de produção antes de distribuir o aplicativo.

## Autor

João Lucas — [LinkedIn](https://www.linkedin.com/in/joaoramoslucas) | [GitHub](https://github.com/joaoramoslucas)
