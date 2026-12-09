---
title: "Tailscale로 집·사무실 PC 원격 접속하기: 포트 개방 없이 RDP · SSH 쓰는 법"
excerpt: "공유기 포트포워딩이나 고정 IP 없이 Tailscale 앱 하나로 Windows 원격 데스크톱(RDP)과 SSH에 접속하는 방법을 정리합니다. 설치부터 MagicDNS, 모바일 접속 앱, 키 만료·접근 제어 같은 보안 설정까지 다룹니다."
categories:
    - Development
    - Network
tags:
    - tailscale
    - remote-access
    - rdp
    - ssh
    - wireguard
    - vpn
    - magicdns
    - guide
last_modified_at: 2026-12-09T14:00:00+09:00
toc: true
toc_sticky: true
---

외부에서 집이나 사무실의 PC에 접속하려면 보통 공유기 포트포워딩, 고정 IP(또는 DDNS), 방화벽 설정이 필요합니다. 그리고 RDP(3389)나 SSH(22) 포트를 인터넷에 직접 열어 두는 것은 공격에 노출되는 위험한 방식입니다.

**Tailscale**은 WireGuard 기반의 메시 VPN으로, 내 기기들을 하나의 사설 네트워크(**tailnet**)로 묶어 줍니다. 각 기기가 `100.x.x.x` 형태의 Tailscale IP를 받고, 공유기 설정 없이 기기끼리 직접 암호화 통신을 합니다. 이 글에서는 Tailscale을 "원격 접속 통로"로 쓰는 방법을 정리합니다.

---

## 1. 동작 방식 한눈에 보기

| 기존 방식 | Tailscale 방식 |
|---|---|
| 공유기에서 3389/22 포트포워딩 | 포트포워딩 불필요 |
| 고정 IP 또는 DDNS 필요 | 기기마다 고정된 Tailscale IP / 이름 부여 |
| 포트가 인터넷에 공개됨 | tailnet에 로그인한 내 기기만 접근 가능 |
| 접속 도구가 서비스마다 제각각 | 기존 RDP·SSH 클라이언트를 그대로 사용 |

Tailscale은 접속 앱이 아니라 **네트워크 계층**입니다. 화면을 보여 주는 것은 여전히 RDP 클라이언트이고, 터미널은 SSH 클라이언트입니다. Tailscale은 둘 사이에 안전한 길만 놓아 줍니다.

---

## 2. 설치와 로그인

접속하려는 기기(원격 PC)와 접속하는 기기(노트북·휴대폰) **양쪽 모두**에 Tailscale을 설치하고 **같은 계정**으로 로그인합니다.

| 플랫폼 | 설치 |
|---|---|
| Windows / macOS | [tailscale.com/download](https://tailscale.com/download)에서 설치 |
| Android / iOS | Play 스토어·App Store에서 "Tailscale" 설치 |
| Linux | 배포판별 설치 스크립트 또는 패키지 사용 (`tailscale up`으로 로그인) |

설치 후 Google, Microsoft, GitHub 등의 계정으로 로그인하면 기기가 tailnet에 등록됩니다. 관리자 콘솔의 [Machines](https://login.tailscale.com/admin/machines) 페이지에서 등록된 기기와 각각의 `100.x.x.x` 주소를 볼 수 있습니다.

> 연결 확인은 접속하는 기기에서 `tailscale ping <기기이름>` 으로 할 수 있습니다.

---

## 3. 기기 이름으로 접속하기: MagicDNS

IP 주소를 외울 필요가 없도록 Tailscale은 **MagicDNS**로 기기 이름을 자동으로 등록합니다. 원격 PC의 컴퓨터 이름이 `home-pc`라면 tailnet 안에서 `home-pc`라는 이름으로 접속할 수 있습니다. 어떤 이름이 쓰이는지는 Machines 페이지에서 확인하세요.

---

## 4. Windows 원격 데스크톱(RDP) 접속

### 4-1. 원격 PC(호스트) 준비

1. Windows가 **Pro 이상** 에디션이어야 합니다. Home 에디션은 RDP 호스트가 될 수 없습니다.
2. **설정 → 시스템 → 원격 데스크톱** 에서 원격 데스크톱을 켭니다.
3. Tailscale을 설치하고 로그인합니다.
4. (선택) 항상 켜 두는 PC라면 Machines 페이지에서 해당 기기의 **Disable key expiry** 를 설정해, 몇 달에 한 번 재인증이 필요해 접속이 끊기는 일을 막을 수 있습니다. 단, 이 설정은 보안을 낮추므로 신뢰하는 기기에만 적용하고 분실 시에는 즉시 키를 폐기하세요.

### 4-2. 접속하기

- **Windows**: 기본 앱인 **원격 데스크톱 연결**을 열고 컴퓨터 칸에 Tailscale IP 또는 MagicDNS 이름을 입력합니다.
- **macOS / iOS / Android**: Microsoft의 원격 데스크톱 앱(Windows App 또는 Remote Desktop)에서 PC를 추가하며 같은 주소를 입력합니다.
- **Linux**: Remmina 또는 `xfreerdp /u:<사용자> /v:<호스트주소>` 를 사용합니다.

접속하는 기기에도 Tailscale이 켜져 있어야 합니다. 휴대폰에서는 Tailscale 앱을 먼저 켜 둔 뒤 RDP 앱을 실행하세요.

---

## 5. SSH 접속

### 5-1. 일반 SSH를 Tailscale 위에서 쓰기

원격 기기에 SSH 서버가 이미 있다면, 주소만 Tailscale IP나 MagicDNS 이름으로 바꾸면 됩니다.

```bash
ssh myuser@home-pc
```

공유기에 22번 포트를 열 필요가 없고, 방화벽에서도 Tailscale 인터페이스에서 오는 접속만 허용해 두면 됩니다.

### 5-2. Tailscale SSH

Tailscale SSH를 켜면 SSH 키 관리 없이 Tailscale의 신원 인증으로 접속하고, 접근 규칙을 tailnet 정책 파일에서 한 곳에서 관리할 수 있습니다.

```bash
tailscale set --ssh
```

- 이 기능의 **서버 쪽은 Linux와 macOS(오픈소스 `tailscale` + `tailscaled` CLI 버전)에서만** 쓸 수 있습니다. **Windows PC에는 SSH 서버로 쓸 수 없으므로** Windows는 위의 RDP를 사용하세요.
- 접속하는 쪽(클라이언트)은 Tailscale이 설치된 어떤 기기든 가능합니다.
- Synology, QNAP에서는 쓸 수 없습니다.
- `tailscaled`를 재시작(업그레이드 포함)하면 진행 중인 Tailscale SSH 세션이 끊깁니다.

정책 파일에서 `root` 같은 위험한 계정은 `check` 모드로 두면, 접속할 때마다(기본 12시간 주기) 다시 인증하도록 강제할 수 있습니다.

```json
"ssh": [
  {
    "action": "check",
    "src": ["autogroup:member"],
    "dst": ["autogroup:self"],
    "users": ["root"]
  }
]
```

---

## 6. 휴대폰으로 접속할 때 쓰는 앱

| 목적 | 앱 | 비고 |
|---|---|---|
| 네트워크 연결 | **Tailscale** (Android / iOS) | 먼저 켜서 연결 상태로 만들어 둔다 |
| Windows 화면 | **Microsoft 원격 데스크톱 / Windows App** | 호스트는 Windows Pro 이상 |
| 터미널 | SSH 클라이언트 앱 (Termius 등) | 주소에 MagicDNS 이름 또는 `100.x.x.x` 입력 |

앱 이름과 화면 구성은 버전에 따라 바뀔 수 있으니, 스토어에서 최신 앱을 확인하세요. 핵심은 **Tailscale 앱이 켜져 있는 상태에서 접속 앱의 주소만 Tailscale 주소로 지정**하는 것입니다.

---

## 7. 보안 체크리스트

1. **2단계 인증**: Tailscale 로그인에 쓰는 계정(Google, Microsoft, GitHub 등)에 2단계 인증을 켜세요. tailnet의 문은 이 계정입니다.
2. **키 만료**: 기본 설정 그대로 두는 것이 안전합니다. 서버처럼 항상 켜 두는 기기에만 선택적으로 키 만료를 해제하세요.
3. **접근 제어(ACL)**: 기기가 늘어나면 정책 파일에서 "내 노트북 → 집 PC의 RDP·SSH만 허용"처럼 필요한 접근만 열어 두세요.
4. **공유기 포트포워딩 제거**: 예전에 열어 둔 3389, 22 포트포워딩이 남아 있다면 Tailscale 접속이 확인된 뒤 반드시 닫으세요.
5. **분실한 기기**: 관리자 콘솔의 Machines 페이지에서 해당 기기를 삭제하거나 키를 폐기합니다.

---

## 8. 자주 막히는 지점

| 증상 | 확인할 것 |
|---|---|
| 접속이 안 됨 | 양쪽 기기가 모두 Tailscale에 로그인되어 있고 같은 tailnet인지, `tailscale ping`이 되는지 |
| 이름으로는 안 되고 IP로만 됨 | MagicDNS 활성화 여부, 기기 이름 확인 |
| RDP 연결 거부 | 호스트의 원격 데스크톱이 켜져 있는지, Windows 에디션이 Pro 이상인지 |
| 어느 날 갑자기 끊김 | 기기 키가 만료되지 않았는지(Machines 페이지에서 확인) |
| 휴대폰에서 접속 불가 | Tailscale 앱이 켜져 있는지(VPN 연결 상태) |

---

## 마무리

Tailscale을 쓰면 포트포워딩·고정 IP·공개 포트 없이 RDP와 SSH를 그대로 쓸 수 있습니다. 새로 배울 접속 도구는 없고, 기존 클라이언트의 접속 주소만 Tailscale 주소로 바꾸면 됩니다.

시작은 이 순서를 권합니다. **① 양쪽 기기에 설치·로그인 → ② 이름으로 `tailscale ping` 확인 → ③ RDP 또는 SSH로 접속 → ④ 공유기 포트포워딩 제거와 2단계 인증 설정.**
