# Arquitetura VoIP

## Fluxo atual

```mermaid
flowchart LR
 A[AppRoot] --> B[SipDebugScreen]
 B --> C[SipClient]
 C --> D[NativeModules.SipNative]
 D --> E[Linphone SDK Android]
 D --> F[NativeEventEmitter]
 F --> B
```

A interface de diagnóstico inicia o cliente SIP, solicita permissão de microfone e apresenta eventos de registro e chamada. O autor relata testes históricos de chamadas com o aplicativo aberto e encerrado; a reprodução desses cenários na revisão atual está pendente.

## Evolução

Há uma segunda interface em src/services/sip/sipNative.ts, baseada em SipNativeModule. Consolidar contratos e eventos antes de conectar as telas de login, discagem e chamada. Validar ciclo de vida, áudio, permissões e recuperação após encerramento em dispositivos reais. A integração iOS não foi confirmada.

## Distribuição

O build release atualmente referencia a assinatura debug. Configurar assinatura de produção fora do controle de versão antes de distribuir. Nunca incluir credenciais SIP reais em código ou logs.
