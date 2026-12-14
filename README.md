# ibm-docs-mcp

https://github.com/Aiden-Kwak/IBM-DOCS-MCP 레파지토리 포크해서 개인적으로 필요한 IBM 제품 Document 추가합니다.
- IBM API Connect / DataPower / Instana / Concert / webMethods 제품군
- IBM Aspera 제품군 (17종)
- IBM App Connect Enterprise / Integration Bus
- IBM MQ 제품군 (4종)
- IBM Sterling 제품군 (18종)

> **Unofficial** - IBM과 공식적으로 관련 없는 커뮤니티 프로젝트입니다.

IBM 제품 공식 문서를 검색하고 조회할 수 있는 비공식 MCP(Model Context Protocol) 서버 모음입니다.

IBM Bob, Claude Code, Claude Desktop 등 MCP를 지원하는 AI 클라이언트에서 사용할 수 있습니다.

## MCP Servers

총 **69개** 개별 서버 + **1개** 통합 서버(`unified`). 각 서버는 `search`, `read`, `toc` 3개 도구를 제공합니다.

### API Connect / DataPower

| Server | Product | Tools |
|--------|---------|-------|
| [apic-docs-mcp](./apic-docs-mcp) | IBM API Connect 12.1.x | `search_apic_docs`, `read_apic_doc`, `get_apic_toc` |
| [idig-docs-mcp](./idig-docs-mcp) | IBM DataPower Interact Gateway 12.1.1 | `search_idig_docs`, `read_idig_doc`, `get_idig_toc` |
| [dpgw-11.0.0-docs-mcp](./dpgw-11.0.0-docs-mcp) | IBM DataPower Gateway 11.0.0 | `search_dpgw1100_docs`, `read_dpgw1100_doc`, `get_dpgw1100_toc` |
| [graphql-docs-mcp](./graphql-docs-mcp) | IBM API Connect for GraphQL Software 1.1.x | `search_graphql_docs`, `read_graphql_doc`, `get_graphql_toc` |

### Instana / Concert

| Server | Product | Tools |
|--------|---------|-------|
| [instana-docs-mcp](./instana-docs-mcp) | IBM Instana Observability | `search_instana_docs`, `read_instana_doc`, `get_instana_toc` |
| [concert-docs-mcp](./concert-docs-mcp) | IBM Concert 2.3.x | `search_concert_docs`, `read_concert_doc`, `get_concert_toc` |

### App Connect / Integration Bus

| Server | Product | Tools |
|--------|---------|-------|
| [ace-docs-mcp](./ace-docs-mcp) | IBM App Connect Enterprise 13.0 | `search_ace_docs`, `read_ace_doc`, `get_ace_toc` |
| [iib-docs-mcp](./iib-docs-mcp) | IBM Integration Bus 10.1.0 | `search_iib_docs`, `read_iib_doc`, `get_iib_toc` |

### webMethods Hybrid Integration

| Server | Product | Tools |
|--------|---------|-------|
| [iwhi-docs-mcp](./iwhi-docs-mcp) | IBM webMethods Hybrid Integration (구성 제품 9종) | `search_iwhi_docs`, `read_iwhi_doc`, `get_iwhi_toc` |

### webMethods 개별 제품

| Server | Product | Tools |
|--------|---------|-------|
| [activetransfer-docs-mcp](./activetransfer-docs-mcp) | IBM webMethods ActiveTransfer 12.1.0 | `search_activetransfer_docs`, `read_activetransfer_doc`, `get_activetransfer_toc` |
| [wminfra-docs-mcp](./wminfra-docs-mcp) | IBM webMethods Infrastructure 12.1.0 | `search_wminfra_docs`, `read_wminfra_doc`, `get_wminfra_toc` |
| [wminstaller-docs-mcp](./wminstaller-docs-mcp) | IBM webMethods Installer 12.1.0 | `search_wminstaller_docs`, `read_wminstaller_doc`, `get_wminstaller_toc` |
| [wmdesigner-docs-mcp](./wmdesigner-docs-mcp) | IBM webMethods Designer 12.1.0 | `search_wmdesigner_docs`, `read_wmdesigner_doc`, `get_wmdesigner_toc` |
| [wmis-docs-mcp](./wmis-docs-mcp) | IBM webMethods Integration Server 12.1.0 | `search_wmis_docs`, `read_wmis_doc`, `get_wmis_toc` |
| [wmmsr-docs-mcp](./wmmsr-docs-mcp) | IBM webMethods Microservices Runtime 12.1.0 | `search_wmmsr_docs`, `read_wmmsr_doc`, `get_wmmsr_toc` |
| [wmcloudstreams-docs-mcp](./wmcloudstreams-docs-mcp) | IBM webMethods CloudStreams 12.1.0 | `search_wmcloudstreams_docs`, `read_wmcloudstreams_doc`, `get_wmcloudstreams_toc` |
| [wmum-docs-mcp](./wmum-docs-mcp) | IBM webMethods Universal Messaging 12.1.0 | `search_wmum_docs`, `read_wmum_doc`, `get_wmum_toc` |
| [wmbroker-docs-mcp](./wmbroker-docs-mcp) | IBM webMethods Broker 12.1.0 | `search_wmbroker_docs`, `read_wmbroker_doc`, `get_wmbroker_toc` |
| [wmmywebmethods-docs-mcp](./wmmywebmethods-docs-mcp) | IBM My webMethods Server 12.1.0 | `search_wmmywebmethods_docs`, `read_wmmywebmethods_doc`, `get_wmmywebmethods_toc` |
| [wmmonitor-docs-mcp](./wmmonitor-docs-mcp) | IBM webMethods Monitor 12.1.0 | `search_wmmonitor_docs`, `read_wmmonitor_doc`, `get_wmmonitor_toc` |
| [wmupdatemgr-docs-mcp](./wmupdatemgr-docs-mcp) | IBM webMethods Update Manager 12.0.0 | `search_wmupdatemgr_docs`, `read_wmupdatemgr_doc`, `get_wmupdatemgr_toc` |
| [wmadapters-docs-mcp](./wmadapters-docs-mcp) | IBM webMethods Adapters | `search_wmadapters_docs`, `read_wmadapters_doc`, `get_wmadapters_toc` |
| [wmdeployer-docs-mcp](./wmdeployer-docs-mcp) | IBM webMethods Deployer 12.1.0 | `search_wmdeployer_docs`, `read_wmdeployer_doc`, `get_wmdeployer_toc` |
| [wmcommandcentral-docs-mcp](./wmcommandcentral-docs-mcp) | IBM webMethods Command Central 12.1.0 | `search_wmcommandcentral_docs`, `read_wmcommandcentral_doc`, `get_wmcommandcentral_toc` |
| [wmb2btrading-docs-mcp](./wmb2btrading-docs-mcp) | IBM webMethods B2B Trading Networks 12.1.0 | `search_wmb2btrading_docs`, `read_wmb2btrading_doc`, `get_wmb2btrading_toc` |
| [wmestandards-docs-mcp](./wmestandards-docs-mcp) | IBM webMethods eStandards | `search_wmestandards_docs`, `read_wmestandards_doc`, `get_wmestandards_toc` |
| [wmpkgregistry-docs-mcp](./wmpkgregistry-docs-mcp) | IBM webMethods Package Registry (SaaS) | `search_wmpkgregistry_docs`, `read_wmpkgregistry_doc`, `get_wmpkgregistry_toc` |
| [wme2emonitoring-docs-mcp](./wme2emonitoring-docs-mcp) | IBM webMethods End-to-End Monitoring (SaaS) | `search_wme2emonitoring_docs`, `read_wme2emonitoring_doc`, `get_wme2emonitoring_toc` |

### IBM Aspera

| Server | Product | Tools |
|--------|---------|-------|
| [aspera-docs-mcp](./aspera-docs-mcp) | IBM Aspera 1.1.x | `search_aspera_docs`, `read_aspera_doc`, `get_aspera_toc` |
| [asperacargo-docs-mcp](./asperacargo-docs-mcp) | IBM Aspera Cargo 4.2 | `search_asperacargo_docs`, `read_asperacargo_doc`, `get_asperacargo_toc` |
| [asperaconnect-docs-mcp](./asperaconnect-docs-mcp) | IBM Aspera Connect 4.2 | `search_asperaconnect_docs`, `read_asperaconnect_doc`, `get_asperaconnect_toc` |
| [asperaconsole-docs-mcp](./asperaconsole-docs-mcp) | IBM Aspera Console 3.4 | `search_asperaconsole_docs`, `read_asperaconsole_doc`, `get_asperaconsole_toc` |
| [asperade-docs-mcp](./asperade-docs-mcp) | Aspera Desktop Client 4.4 | `search_asperade_docs`, `read_asperade_doc`, `get_asperade_toc` |
| [asperawebapps-docs-mcp](./asperawebapps-docs-mcp) | IBM Aspera Enterprise WebApps | `search_asperawebapps_docs`, `read_asperawebapps_doc`, `get_asperawebapps_toc` |
| [asperafasp-docs-mcp](./asperafasp-docs-mcp) | Aspera FASP Proxy 1.4 | `search_asperafasp_docs`, `read_asperafasp_doc`, `get_asperafasp_toc` |
| [asperafaspex-docs-mcp](./asperafaspex-docs-mcp) | IBM Aspera Faspex 5.0 | `search_asperafaspex_docs`, `read_asperafaspex_doc`, `get_asperafaspex_toc` |
| [asperafaspio-docs-mcp](./asperafaspio-docs-mcp) | IBM Aspera faspio 1.3 | `search_asperafaspio_docs`, `read_asperafaspio_doc`, `get_asperafaspio_toc` |
| [asperahste-docs-mcp](./asperahste-docs-mcp) | IBM Aspera High-Speed Transfer Endpoint (HSTE) 4.4 | `search_asperahste_docs`, `read_asperahste_doc`, `get_asperahste_toc` |
| [asperahsts-docs-mcp](./asperahsts-docs-mcp) | IBM Aspera High-Speed Transfer Server (HSTS) 4.4 | `search_asperahsts_docs`, `read_asperahsts_doc`, `get_asperahsts_toc` |
| [asperalite-docs-mcp](./asperalite-docs-mcp) | IBM Aspera Lite | `search_asperalite_docs`, `read_asperalite_doc`, `get_asperalite_toc` |
| [asperaoc-docs-mcp](./asperaoc-docs-mcp) | IBM Aspera On Cloud | `search_asperaoc_docs`, `read_asperaoc_doc`, `get_asperaoc_toc` |
| [asperaorch-docs-mcp](./asperaorch-docs-mcp) | IBM Aspera Orchestrator 4.1.0 | `search_asperaorch_docs`, `read_asperaorch_doc`, `get_asperaorch_toc` |
| [asperaproxy-docs-mcp](./asperaproxy-docs-mcp) | IBM Aspera Proxy Gateway 2.3 | `search_asperaproxy_docs`, `read_asperaproxy_doc`, `get_asperaproxy_toc` |
| [asperashares-docs-mcp](./asperashares-docs-mcp) | IBM Aspera Shares 1.11.0 | `search_asperashares_docs`, `read_asperashares_doc`, `get_asperashares_toc` |
| [asperavalidator-docs-mcp](./asperavalidator-docs-mcp) | IBM Aspera Validator 1.0 | `search_asperavalidator_docs`, `read_asperavalidator_doc`, `get_asperavalidator_toc` |

### IBM MQ

| Server | Product | Tools |
|--------|---------|-------|
| [ibmmq-docs-mcp](./ibmmq-docs-mcp) | IBM MQ 10.0.0 | `search_ibmmq_docs`, `read_ibmmq_doc`, `get_ibmmq_toc` |
| [ibmmqappliance-docs-mcp](./ibmmqappliance-docs-mcp) | IBM MQ Appliance 10.0.0 | `search_ibmmqappliance_docs`, `read_ibmmqappliance_doc`, `get_ibmmqappliance_toc` |
| [ibmmqaas-docs-mcp](./ibmmqaas-docs-mcp) | IBM MQ as a Service | `search_ibmmqaas_docs`, `read_ibmmqaas_doc`, `get_ibmmqaas_toc` |
| [ibmmqhpe-docs-mcp](./ibmmqhpe-docs-mcp) | IBM MQ for HPE NonStop 8.1.0 | `search_ibmmqhpe_docs`, `read_ibmmqhpe_doc`, `get_ibmmqhpe_toc` |

### IBM Sterling

| Server | Product | Tools |
|--------|---------|-------|
| [sterlingagenthub-docs-mcp](./sterlingagenthub-docs-mcp) | IBM Sterling Agent Hub 1.0.0 | `search_sterlingagenthub_docs`, `read_sterlingagenthub_doc`, `get_sterlingagenthub_toc` |
| [sterlingb2bsaas-docs-mcp](./sterlingb2bsaas-docs-mcp) | IBM Sterling B2B Integration SaaS | `search_sterlingb2bsaas_docs`, `read_sterlingb2bsaas_doc`, `get_sterlingb2bsaas_toc` |
| [sterlingb2bsuite-docs-mcp](./sterlingb2bsuite-docs-mcp) | IBM Sterling B2B Integration Suite 2.1.1 | `search_sterlingb2bsuite_docs`, `read_sterlingb2bsuite_doc`, `get_sterlingb2bsuite_toc` |
| [sterlingb2bi-docs-mcp](./sterlingb2bi-docs-mcp) | IBM Sterling B2B Integrator 6.2.2 | `search_sterlingb2bi_docs`, `read_sterlingb2bi_doc`, `get_sterlingb2bi_toc` |
| [sterlingb2biagents-docs-mcp](./sterlingb2biagents-docs-mcp) | IBM Sterling B2B Integrator and File Gateway Agents | `search_sterlingb2biagents_docs`, `read_sterlingb2biagents_doc`, `get_sterlingb2biagents_toc` |
| [sterlingcallcenter-docs-mcp](./sterlingcallcenter-docs-mcp) | IBM Sterling Call Center 10.0.0 | `search_sterlingcallcenter_docs`, `read_sterlingcallcenter_doc`, `get_sterlingcallcenter_toc` |
| [sterlingcpq-docs-mcp](./sterlingcpq-docs-mcp) | IBM Sterling Configure Price Quote 10.0.0 | `search_sterlingcpq_docs`, `read_sterlingcpq_doc`, `get_sterlingcpq_toc` |
| [sterlingcd-docs-mcp](./sterlingcd-docs-mcp) | IBM Sterling Connect:Direct 6.5.0 | `search_sterlingcd_docs`, `read_sterlingcd_doc`, `get_sterlingcd_toc` |
| [sterlingcdi5os-docs-mcp](./sterlingcdi5os-docs-mcp) | IBM Sterling Connect:Direct for i5/OS 3.8.0 | `search_sterlingcdi5os_docs`, `read_sterlingcdi5os_doc`, `get_sterlingcdi5os_toc` |
| [sterlingeas-docs-mcp](./sterlingeas-docs-mcp) | IBM Sterling External Authentication Server 6.1.2 | `search_sterlingeas_docs`, `read_sterlingeas_doc`, `get_sterlingeas_toc` |
| [sterlingip-docs-mcp](./sterlingip-docs-mcp) | IBM Sterling Intelligent Promising | `search_sterlingip_docs`, `read_sterlingip_doc`, `get_sterlingip_toc` |
| [sterlingoms-docs-mcp](./sterlingoms-docs-mcp) | IBM Sterling Order Management System | `search_sterlingoms_docs`, `read_sterlingoms_doc`, `get_sterlingoms_toc` |
| [sterlingomssoftware-docs-mcp](./sterlingomssoftware-docs-mcp) | IBM Sterling Order Management System Software 10.0.0 | `search_sterlingomssoftware_docs`, `read_sterlingomssoftware_doc`, `get_sterlingomssoftware_toc` |
| [sterlingpem-docs-mcp](./sterlingpem-docs-mcp) | IBM Sterling Partner Engagement Manager 6.3.0 | `search_sterlingpem_docs`, `read_sterlingpem_doc`, `get_sterlingpem_toc` |
| [sterlingsft-docs-mcp](./sterlingsft-docs-mcp) | IBM Secure File Transfer | `search_sterlingsft_docs`, `read_sterlingsft_doc`, `get_sterlingsft_toc` |
| [sterlingsecureproxy-docs-mcp](./sterlingsecureproxy-docs-mcp) | IBM Sterling Secure Proxy 6.2.2 | `search_sterlingsecureproxy_docs`, `read_sterlingsecureproxy_doc`, `get_sterlingsecureproxy_toc` |
| [sterlingstoreengagement-docs-mcp](./sterlingstoreengagement-docs-mcp) | IBM Sterling Store Engagement | `search_sterlingstoreengagement_docs`, `read_sterlingstoreengagement_doc`, `get_sterlingstoreengagement_toc` |
| [sterlingtx-docs-mcp](./sterlingtx-docs-mcp) | IBM Sterling Transformation Extender 11.0.3 | `search_sterlingtx_docs`, `read_sterlingtx_doc`, `get_sterlingtx_toc` |

### BigMemory / Terracotta

| Server | Product | Tools |
|--------|---------|-------|
| [bigmemorymax-docs-mcp](./bigmemorymax-docs-mcp) | IBM BigMemory Max 4.5.1 | `search_bigmemorymax_docs`, `read_bigmemorymax_doc`, `get_bigmemorymax_toc` |
| [terracotta-docs-mcp](./terracotta-docs-mcp) | IBM Terracotta 12.1.0 | `search_terracotta_docs`, `read_terracotta_doc`, `get_terracotta_toc` |

각 서버는 3가지 공통 도구를 제공합니다:
- **search** - 키워드로 문서 검색 (페이지네이션 지원)
- **read** - 특정 문서 페이지를 Markdown으로 조회
- **toc** - 전체 목차(TOC) 구조 조회 (섹션 필터 가능)

> 개별 서버를 모두 등록하는 대신 **[통합 서버(unified)](#통합-서버-권장)** 하나로 전 제품을 다루는 것을 권장합니다.

## Quick Start

npm workspaces 단일 트리입니다. **루트에서 한 번** 설치/빌드하면 모든 서버가 빌드됩니다.

```bash
git clone https://github.com/billybeom/IBM-DOCS-MCP.git
cd IBM-DOCS-MCP
npm install
npm run build
```

빌드 결과는 종전과 같은 `<서버>/dist/index.js` 에 생성되므로, 기존 MCP 클라이언트 설정을 그대로 쓰면 됩니다.

| 명령 | 설명 |
|---|---|
| `npm run build` | 변경된 패키지만 증분 빌드 (`tsc -b`) |
| `npm run rebuild` | 전체 클린 후 재빌드 |
| `npm run dump-tools` | 전 서버를 띄워 `tools/list` 결과를 JSON 으로 출력 (변경 전후 비교용) |

특정 서버 하나만 빌드하려면 `cd apic-docs-mcp && npm run build` 도 됩니다 (공용 코어가 먼저 빌드됩니다).

## 구조

서버마다 같은 코드 3파일(≈330줄)이 복제돼 있던 것을 공용 코어 하나로 합쳤습니다.
서버별로 실제 달랐던 값(제품 키, 툴 이름, 설명 문구)은 전부 레지스트리에 데이터로 모여 있습니다.

```
IBM-DOCS-MCP/
├── package.json              # workspaces 루트
├── package-lock.json         # 1개 (서버별 lock 없음)
├── core/                     # @ibm-docs-mcp/core
│   └── src/
│       ├── products.ts         # ★ 제품 레지스트리 — 제품을 추가하는 곳
│       ├── ibm-docs-api.ts     # IBM Docs API 클라이언트 (검색/TOC/콘텐츠)
│       ├── utils.ts            # HTML → Markdown 변환 (jsdom/turndown 지연 로드)
│       ├── toc-view.ts         # TOC 렌더링 (레거시/통합 공용)
│       ├── routing-hints.ts    # product enum 설명 — 제품 구분 힌트
│       ├── diagnostics.ts      # 종료 진단 로깅 (stderr 동기 출력)
│       ├── server.ts           # 제품별 서버 (레거시, 툴 3개)
│       └── unified.ts          # 통합 서버 (툴 3개 + product 파라미터)
├── unified/src/index.ts        # 통합 서버 엔트리 (3줄)
├── apic-docs-mcp/src/index.ts  # 제품별 엔트리 (3줄)
├── … 나머지 서버도 동일
└── scripts/
    ├── dump-tools.mjs          # 툴 표면 덤프 (변경 전후 비교용)
    └── eval-routing.mjs        # 제품 라우팅 정확도 측정
```

각 서버 엔트리는 이게 전부입니다:

```ts
#!/usr/bin/env node

import { runServer, PRODUCTS } from "@ibm-docs-mcp/core";

runServer(PRODUCTS.apic);
```

## 아키텍처 — Lazy Loading

`jsdom`과 `turndown` 같은 대형 의존성은 **`read` 도구가 처음 호출될 때** `createRequire`를 통해 동기 로드됩니다. 최상단 `import`로 올려두면 `server.connect()` 전에 모두 로드되어 MCP stdio 연결이 수백 ms 지연되는데, 특히 콜드 파일 캐시 환경에서 크게 나타납니다(jsdom 계열만 node_modules 파일의 17.5%를 차지합니다).

```ts
// core/src/utils.ts — 지연 로드 패턴
const require = createRequire(import.meta.url);

let turndownCtor: TurndownCtor | undefined;
const loadTurndown = (): TurndownCtor =>
  (turndownCtor ??= require("turndown") as TurndownCtor);
```

`stdout`에는 MCP JSON-RPC 프레임 외의 출력을 절대 쓰지 않습니다. 진단/에러는 `stderr` 또는 `diagnostics.ts`의 `writeSync(2, …)` 동기 출력을 사용합니다.

## 새 제품 추가하기

1. `core/src/products.ts` 에 블록 하나 추가 (제품 키, 툴 이름, 설명 문구)
2. `core/src/routing-hints.ts` 에 요약 설명 및 혼동 방지 주의사항 추가
3. `<제품>-docs-mcp/` 폴더에 `package.json` / `tsconfig.json` / 3줄짜리 `src/index.ts`
4. 루트 `package.json` 의 `workspaces` 와 `tsconfig.json` 의 `references` 에 등록
5. `npm install && npm run build`
6. (선택) 라우팅 평가에 포함하려면 `node scripts/eval-routing.mjs --add-labels <제품id>,<제품id>` — 해당 제품의 라벨만 만들어 `scripts/routing-labels.json` 에 병합합니다 (기존 라벨은 유지).

IWHI 처럼 구성 제품이 여러개면 `components` 에 제품 키를 나열하면 됩니다.
`components` 가 2개 이상이면 TOC 가 제품별로 그룹핑되고 `product` 필터가 자동으로 붙습니다.
`langs` 를 지정하면 `lang` 파라미터가 노출됩니다.

## 통합 서버 (권장)

제품별 서버 대신 **서버 하나 · 툴 3개**로 전 제품을 다룹니다. 제품은 툴 이름이 아니라 `product` 파라미터로 지정합니다.

| | 제품별 서버 (레거시) | 통합 서버 |
|---|---|---|
| MCP 서버 항목 | 69개 | **1개** |
| 툴 | 207개 | **3개** |
| 제품 추가 시 | 폴더 + 설정 항목 추가 | `products.ts` 한 블록 |

```json
{
  "mcpServers": {
    "ibm-docs": {
      "command": "node",
      "args": ["C:/Work/McpTools/IBM-DOCS-MCP/unified/dist/index.js"]
    }
  }
}
```

**프로젝트별로 제품 고정** — `IBM_DOCS_PRODUCTS` 로 노출 제품을 좁힙니다. 제품이 하나로 좁혀지면 `product` 파라미터가 스키마에서 아예 사라져, 모델이 제품을 고를 일이 없어집니다.

```json
{ "mcpServers": { "ibm-docs": {
  "command": "node",
  "args": ["C:/Work/McpTools/IBM-DOCS-MCP/unified/dist/index.js"],
  "env": { "IBM_DOCS_PRODUCTS": "apic,idig" }
}}}
```

### 툴

| Tool | 설명 |
|---|---|
| `search_ibm_docs` | `product` 지정 시 해당 제품 검색. **생략하면 전 제품을 검색해 제품별로 묶어** 반환(라우팅 모드) — 어느 제품인지 모를 때 여기서 고르면 됩니다. |
| `read_ibm_doc` | 문서를 Markdown 으로 조회. href 가 제품 키를 포함하므로 `product` 인자가 필요 없습니다. |
| `get_ibm_toc` | 인자 없이 호출하면 제품 목록, `product` 지정 시 최상위 섹션, `section` 까지 주면 전체 트리. `component` 는 구성 제품 하나로 좁힐 때 씁니다(펼치지는 않습니다). `depth` 로 몇 단계까지 펼칠지 지정할 수 있습니다. 결과는 24,000자를 넘으면 더 좁히라는 안내와 함께 잘립니다 — 클라이언트의 툴 결과 크기 제한을 넘기면 통째로 버려지기 때문입니다. |

큰 섹션은 `section` 으로 더 좁힐 수 없으므로 `depth` 로 단계를 내려갑니다. `apic` 의 `Installing` 섹션 기준:

```
depth 2      776자        depth 4   15,031자
depth 3    3,456자        전체      68,438자  (24,000자에서 잘림)
```

### 라우팅 정확도

`npm run eval-routing` 으로 측정합니다. 각 제품 TOC 의 실제 문서 제목을 질의로 삼아 "올바른 제품이 결과에 드러나는가"를 봅니다.

| | 결과 |
|---|---|
| 라우팅 모드 결과에 정답 제품 포함 | **95.9%** (189/197) |
| 평균 제품 그룹 수 | 8.2개 |

라벨 197개(제품 34종, 제품당 최대 6개) 기준입니다. 라벨이 없는 제품은 측정에 포함되지 않습니다. Sterling 제품군은 OMS 계열(`sterlingoms`, `sterlingcallcenter`, `sterlingstoreengagement`, `sterlingcpq`)끼리 문서가 겹쳐 제품 1위 적중률이 낮습니다.

제품별 개별 검색을 여러 번 하는 방식(fan-out)도 시험했지만, **검색 1회를 제품별로 묶는 쪽이 요청 수는 1/6 이면서 정답 포함률은 더 높았습니다**.

남는 한계는 알고리즘이 아니라 **제품 겹침**입니다 — `iwhi` 는 API Connect 와 API Connect for GraphQL 을 구성 제품으로 품고 있어 `apic`/`graphql` 과 실제로 겹칩니다. 라우팅 결과에 구성 제품 라벨을 함께 실어 이 겹침이 모델에게 보이도록 했고(`component` 필드), `product` 설명에도 혼동 쌍을 명시해 두었습니다.

## Configuration

### IBM Bob

전역 설정(`~/.bob/mcp_settings.json`) 또는 프로젝트 설정(`.bob/mcp.json`)에 추가:

```json
{
  "mcpServers": {
    "ibm-docs": {
      "command": "node",
      "args": ["/absolute/path/to/IBM-DOCS-MCP/unified/dist/index.js"]
    }
  }
}
```

### Claude Code

**방법 1: CLI 명령어** (권장)

```bash
claude mcp add ibm-docs -- node /absolute/path/to/IBM-DOCS-MCP/unified/dist/index.js
```

**방법 2: `.mcp.json`** (프로젝트 루트에 생성, 팀 공유용)

```json
{
  "mcpServers": {
    "ibm-docs": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/IBM-DOCS-MCP/unified/dist/index.js"]
    }
  }
}
```

### Claude Desktop

`claude_desktop_config.json`에 추가:

```json
{
  "mcpServers": {
    "ibm-docs": {
      "command": "node",
      "args": ["/absolute/path/to/IBM-DOCS-MCP/unified/dist/index.js"]
    }
  }
}
```

> 여러 서버를 동시에 사용하려면 `mcpServers` 안에 서버를 추가하면 됩니다.
> `alwaysAllow`를 설정하면 도구 사용 시 매번 승인하지 않아도 됩니다.
> `.mcp.json`의 환경변수는 `${VAR:-default}` 문법을 지원합니다.

## Tech Stack

- TypeScript + Node.js (npm workspaces 모노레포, TypeScript project references)
- `@modelcontextprotocol/sdk` - MCP 프로토콜 구현
- `jsdom` + `turndown` - HTML to Markdown 변환 (Lazy Loading — 첫 `read` 호출 시 로드)
- IBM Docs API (`ibm.com/docs/api/v1`) - 문서 검색 및 조회

## License

MIT
