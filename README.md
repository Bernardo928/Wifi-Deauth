# Wifi-Deauth

Automatiza ataque de desautenticação Wi-Fi. Pede só o SSID — resto é automático: detecta placa, sobe modo monitor, escaneia, trava canal, faz deauth.

## ⚠️ Aviso Legal

Uso exclusivo em **pentest autorizado**, com permissão explícita e por escrito do dono da rede/infraestrutura.

- Testar rede sem autorização é crime (Lei 12.737/2012 no Brasil, e leis equivalentes em outros países).
- Autor não se responsabiliza por uso indevido, dano ou consequência legal.
- Responsabilidade total do usuário final.
- Ferramenta fornecida "como está", sem garantias.

Ao usar, você concorda que tem autorização para testar o alvo.

## Como funciona

1. Pede o SSID (ou recebe por argumento).
2. Tenta achar o AP em modo gerenciado (`iw scan`, até 25s) — evita subir monitor à toa.
3. Se não achar, sobe modo monitor (via `airmon-ng` ou `iw` direto) e escaneia com `airodump-ng` em todos os canais 2.4+5 GHz.
4. Se o SSID não aparecer no tempo do scan, lista as redes vistas numeradas e pede a escolha.
5. Trava o canal do AP (com até 3 tentativas/confirmação) e dispara `aireplay-ng --deauth`.
6. Opcionalmente captura `.cap`/`.csv` da sessão com `airodump-ng` em paralelo.
7. `Ctrl+C` restaura a placa (volta a managed, religa NetworkManager/wpa_supplicant) e limpa arquivos temporários.

## Requisitos

- Linux (testado em Kali)
- `iw`, `aircrack-ng` (`airodump-ng`, `aireplay-ng`), opcional `airmon-ng`
- `python3` (opcional, mas recomendado — parsing mais robusto do scan/CSV; cai pra `awk` se ausente)
- Placa Wi-Fi com suporte a modo monitor
- Root (o script reexecuta com `sudo` sozinho se precisar)

## Instalação

```bash
sudo apt install iw aircrack-ng python3
git clone <repo>
cd wifi-deauth
chmod +x wifi-deauth.sh
```

## Uso

```bash
sudo ./wifi-deauth.sh "MinhaRede"
./wifi-deauth.sh                                  # pede o SSID
sudo ./wifi-deauth.sh "MinhaRede" --seconds 120
sudo ./wifi-deauth.sh "MinhaRede" --count 50
sudo ./wifi-deauth.sh "MinhaRede" --client AA:BB:CC:DD:EE:FF
sudo ./wifi-deauth.sh "MinhaRede" --dry-run       # só scan, sem deauth
sudo ./wifi-deauth.sh --all                       # deauth em todas as redes vistas
```

### Opções

| Opção | Descrição |
|---|---|
| `--iface PLACA` | placa Wi-Fi (padrão: autodetecta) |
| `--client MAC` | alvo só este cliente (padrão: broadcast `ff:ff:ff:ff:ff:ff`) |
| `--seconds N` | para após N segundos (padrão: infinito, até Ctrl+C) |
| `--count N` | envia N pacotes deauth e para |
| `--scan-seconds N` | tempo máximo do scan em monitor (padrão: 60, mín. 5) |
| `--no-capture` | não grava `.cap`/`.csv` durante o deauth |
| `--dry-run` | só entra em monitor, escaneia e sai |
| `--all` | deauth em todas as redes encontradas, uma após outra |
| `--debug` | `set -x` + preserva arquivos temporários do scan |
| `-h`, `--help` | ajuda |

`--count` e `--seconds` são mutuamente exclusivos.

## Saída

Capturas (quando habilitadas) ficam em `./captures/deauth-<ssid>-<timestamp>.*`.

## Limitações conhecidas

- Depende de a placa suportar modo monitor.
- Canal 5 GHz travado sem confirmação do driver gera aviso, não erro fatal.
- `--all` sem `--seconds`/`--count` usa 30s por rede por padrão.

## Licença

GPL-2.0 — veja [LICENSE](LICENSE) para texto completo.
