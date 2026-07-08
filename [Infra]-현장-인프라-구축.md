> [!NOTE]
> 작성일 : 26/07/08<br>
> 작성자 : 정현후<br>

---

### 목적
자체 인프라 구축에 대한 아키텍쳐 및 데이터 전송 시나리오에 대해 팀원 및 외부에 공유하기 위한 기초 자료

### 목차
[1. 전체 아키텍쳐 플로우](###1.-전체-아키텍쳐-플로우)<br>
[2. 아키텍쳐 설명](#2.-아키텍쳐-설명)<br>
[3. 구성 연결 상세](#3.-구성-연결-상세)<br>
[4. 주요 데이터 흐름](#4.-주요-데이터-흐름)<br>

---
### 1. 전체 아키텍쳐 플로우

```mermaid
---
config:
  flowchart:
    curve: linear
---
flowchart LR
    sensor_a:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9ImN1cnJlbnRDb2xvciI+CgkJPHBhdGggZD0iTTEyIDE1YTMgMyAwIDEgMCAwLTZhMyAzIDAgMCAwIDAgNiIgLz4KCQk8cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yMiAxMmMwIDUuNTIzLTQuNDc3IDEwLTEwIDEwUzIgMTcuNTIzIDIgMTJTNi40NzcgMiAxMiAyczEwIDQuNDc3IDEwIDEwbS0yIDBhOCA4IDAgMSAxLTE2IDBhOCA4IDAgMCAxIDE2IDAiIGNsaXAtcnVsZT0iZXZlbm9kZCIgLz4KCTwvZz4KPC9zdmc+Cg==", label: "엣지 센서", pos: "t", h: "60", constraint: "on"}
    sensor_b:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9ImN1cnJlbnRDb2xvciI+CgkJPHBhdGggZD0iTTEyIDE1YTMgMyAwIDEgMCAwLTZhMyAzIDAgMCAwIDAgNiIgLz4KCQk8cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yMiAxMmMwIDUuNTIzLTQuNDc3IDEwLTEwIDEwUzIgMTcuNTIzIDIgMTJTNi40NzcgMiAxMiAyczEwIDQuNDc3IDEwIDEwbS0yIDBhOCA4IDAgMSAxLTE2IDBhOCA4IDAgMCAxIDE2IDAiIGNsaXAtcnVsZT0iZXZlbm9kZCIgLz4KCTwvZz4KPC9zdmc+Cg==", label: "엣지 센서", pos: "t", h: "60", constraint: "on"}
    sensor_c:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9ImN1cnJlbnRDb2xvciI+CgkJPHBhdGggZD0iTTEyIDE1YTMgMyAwIDEgMCAwLTZhMyAzIDAgMCAwIDAgNiIgLz4KCQk8cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yMiAxMmMwIDUuNTIzLTQuNDc3IDEwLTEwIDEwUzIgMTcuNTIzIDIgMTJTNi40NzcgMiAxMiAyczEwIDQuNDc3IDEwIDEwbS0yIDBhOCA4IDAgMSAxLTE2IDBhOCA4IDAgMCAxIDE2IDAiIGNsaXAtcnVsZT0iZXZlbm9kZCIgLz4KCTwvZz4KPC9zdmc+Cg==", label: "엣지 센서", pos: "t", h: "60", constraint: "on"}
    sensor_d:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9ImN1cnJlbnRDb2xvciI+CgkJPHBhdGggZD0iTTEyIDE1YTMgMyAwIDEgMCAwLTZhMyAzIDAgMCAwIDAgNiIgLz4KCQk8cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yMiAxMmMwIDUuNTIzLTQuNDc3IDEwLTEwIDEwUzIgMTcuNTIzIDIgMTJTNi40NzcgMiAxMiAyczEwIDQuNDc3IDEwIDEwbS0yIDBhOCA4IDAgMSAxLTE2IDBhOCA4IDAgMCAxIDE2IDAiIGNsaXAtcnVsZT0iZXZlbm9kZCIgLz4KCTwvZz4KPC9zdmc+Cg==", label: "엣지 센서", pos: "t", h: "60", constraint: "on"}
    server:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxwYXRoIGZpbGw9Im5vbmUiIHN0cm9rZT0iY3VycmVudENvbG9yIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiIHN0cm9rZS13aWR0aD0iMiIgZD0iTTQuNSAxMWgxNU02Ljk5OSAxNEgxMG02Ljk5OSAwSDE3TTQgMTZ2LTQuMDU2YTQgNCAwIDAgMSAuNDIyLTEuNzg5TDYgN2gxMmwxLjU3OCAzLjE1NWE0IDQgMCAwIDEgLjQyMiAxLjc5VjE2YTEgMSAwIDAgMS0xIDFINWExIDEgMCAwIDEtMS0xIiAvPgo8L3N2Zz4K", label: "엣지 서버", pos: "t", h: "80", constraint: "on"}
    db:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iY3VycmVudENvbG9yIiBzdHJva2Utd2lkdGg9IjEuNSI+CgkJPHBhdGggZD0iTTUgMTJ2NnMwIDMgNyAzczctMyA3LTN2LTYiIC8+CgkJPHBhdGggZD0iTTUgNnY2czAgMyA3IDNzNy0zIDctM1Y2IiAvPgoJCTxwYXRoIGQ9Ik0xMiAzYzcgMCA3IDMgNyAzczAgMy03IDNzLTctMy03LTNzMC0zIDctM1oiIC8+Cgk8L2c+Cjwvc3ZnPgo=", label: "데이터베이스", pos: "t", h: "70", constraint: "on"}
    storage:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgNTEyIDUxMiI+Cgk8cGF0aCBkPSJNMCAwaDUxMnY1MTJIMHoiIGZpbGw9Im5vbmUiIC8+Cgk8cGF0aCBmaWxsPSJjdXJyZW50Q29sb3IiIGQ9Ik0xNiA0OHY0MTZoNDgwVjQ4Wm00NDggMzg0SDQ4di05Nmg0MTZabTAtMTI4SDQ4di05Nmg0MTZaTTQ4IDE3NlY4MGg0MTZ2OTZaIiAvPgoJPHBhdGggZmlsbD0iY3VycmVudENvbG9yIiBkPSJNODAgMTEyaDMydjMySDgwem0wIDEyOGgzMnYzMkg4MHptMCAxMjhoMzJ2MzJIODB6IiAvPgo8L3N2Zz4K", label: "스토리지", pos: "t", h: "60", constraint: "on"}
    control_backend:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iY3VycmVudENvbG9yIiBzdHJva2Utd2lkdGg9IjEuNSI+CgkJPHBhdGggZD0iTTIgMTdjMC0xLjg4NiAwLTIuODI4LjU4Ni0zLjQxNFM0LjExNCAxMyA2IDEzaDEyYzEuODg2IDAgMi44MjggMCAzLjQxNC41ODZTMjIgMTUuMTE0IDIyIDE3czAgMi44MjgtLjU4NiAzLjQxNFMxOS44ODYgMjEgMTggMjFINmMtMS44ODYgMC0yLjgyOCAwLTMuNDE0LS41ODZTMiAxOC44ODYgMiAxN1pNMiA2YzAtMS44ODYgMC0yLjgyOC41ODYtMy40MTRTNC4xMTQgMiA2IDJoMTJjMS44ODYgMCAyLjgyOCAwIDMuNDE0LjU4NlMyMiA0LjExNCAyMiA2czAgMi44MjgtLjU4NiAzLjQxNFMxOS44ODYgMTAgMTggMTBINmMtMS44ODYgMC0yLjgyOCAwLTMuNDE0LS41ODZTMiA3Ljg4NiAyIDZaIiAvPgoJCTxwYXRoIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgZD0iTTExIDZoN002IDZoMm0zIDExaDdNNiAxN2gyIiAvPgoJPC9nPgo8L3N2Zz4K", label: "컨트롤 백엔드", pos: "t", h: "60", constraint: "on"}
    data_backend:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iY3VycmVudENvbG9yIiBzdHJva2Utd2lkdGg9IjEuNSI+CgkJPHBhdGggZD0iTTIgMTdjMC0xLjg4NiAwLTIuODI4LjU4Ni0zLjQxNFM0LjExNCAxMyA2IDEzaDEyYzEuODg2IDAgMi44MjggMCAzLjQxNC41ODZTMjIgMTUuMTE0IDIyIDE3czAgMi44MjgtLjU4NiAzLjQxNFMxOS44ODYgMjEgMTggMjFINmMtMS44ODYgMC0yLjgyOCAwLTMuNDE0LS41ODZTMiAxOC44ODYgMiAxN1pNMiA2YzAtMS44ODYgMC0yLjgyOC41ODYtMy40MTRTNC4xMTQgMiA2IDJoMTJjMS44ODYgMCAyLjgyOCAwIDMuNDE0LjU4NlMyMiA0LjExNCAyMiA2czAgMi44MjgtLjU4NiAzLjQxNFMxOS44ODYgMTAgMTggMTBINmMtMS44ODYgMC0yLjgyOCAwLTMuNDE0LS41ODZTMiA3Ljg4NiAyIDZaIiAvPgoJCTxwYXRoIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgZD0iTTExIDZoN002IDZoMm0zIDExaDdNNiAxN2gyIiAvPgoJPC9nPgo8L3N2Zz4K", label: "데이터 백엔드", pos: "t", h: "60", constraint: "on"}
    mqtt:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iY3VycmVudENvbG9yIiBzdHJva2Utd2lkdGg9IjEuNSI+CgkJPHBhdGggZD0iTTIgMTdjMC0xLjg4NiAwLTIuODI4LjU4Ni0zLjQxNFM0LjExNCAxMyA2IDEzaDEyYzEuODg2IDAgMi44MjggMCAzLjQxNC41ODZTMjIgMTUuMTE0IDIyIDE3czAgMi44MjgtLjU4NiAzLjQxNFMxOS44ODYgMjEgMTggMjFINmMtMS44ODYgMC0yLjgyOCAwLTMuNDE0LS41ODZTMiAxOC44ODYgMiAxN1pNMiA2YzAtMS44ODYgMC0yLjgyOC41ODYtMy40MTRTNC4xMTQgMiA2IDJoMTJjMS44ODYgMCAyLjgyOCAwIDMuNDE0LjU4NlMyMiA0LjExNCAyMiA2czAgMi44MjgtLjU4NiAzLjQxNFMxOS44ODYgMTAgMTggMTBINmMtMS44ODYgMC0yLjgyOCAwLTMuNDE0LS41ODZTMiA3Ljg4NiAyIDZaIiAvPgoJCTxwYXRoIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgZD0iTTExIDZoN002IDZoMm0zIDExaDdNNiAxN2gyIiAvPgoJPC9nPgo8L3N2Zz4K", label: "MQTT", pos: "t", h: "60", constraint: "on"}
    serving_backend:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iY3VycmVudENvbG9yIiBzdHJva2Utd2lkdGg9IjEuNSI+CgkJPHBhdGggZD0iTTIgMTdjMC0xLjg4NiAwLTIuODI4LjU4Ni0zLjQxNFM0LjExNCAxMyA2IDEzaDEyYzEuODg2IDAgMi44MjggMCAzLjQxNC41ODZTMjIgMTUuMTE0IDIyIDE3czAgMi44MjgtLjU4NiAzLjQxNFMxOS44ODYgMjEgMTggMjFINmMtMS44ODYgMC0yLjgyOCAwLTMuNDE0LS41ODZTMiAxOC44ODYgMiAxN1pNMiA2YzAtMS44ODYgMC0yLjgyOC41ODYtMy40MTRTNC4xMTQgMiA2IDJoMTJjMS44ODYgMCAyLjgyOCAwIDMuNDE0LjU4NlMyMiA0LjExNCAyMiA2czAgMi44MjgtLjU4NiAzLjQxNFMxOS44ODYgMTAgMTggMTBINmMtMS44ODYgMC0yLjgyOCAwLTMuNDE0LS41ODZTMiA3Ljg4NiAyIDZaIiAvPgoJCTxwYXRoIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgZD0iTTExIDZoN002IDZoMm0zIDExaDdNNiAxN2gyIiAvPgoJPC9nPgo8L3N2Zz4K", label: "서빙 백엔드", pos: "t", h: "60", constraint: "on"}
    ops_backend:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iY3VycmVudENvbG9yIiBzdHJva2Utd2lkdGg9IjEuNSI+CgkJPHBhdGggZD0iTTIgMTdjMC0xLjg4NiAwLTIuODI4LjU4Ni0zLjQxNFM0LjExNCAxMyA2IDEzaDEyYzEuODg2IDAgMi44MjggMCAzLjQxNC41ODZTMjIgMTUuMTE0IDIyIDE3czAgMi44MjgtLjU4NiAzLjQxNFMxOS44ODYgMjEgMTggMjFINmMtMS44ODYgMC0yLjgyOCAwLTMuNDE0LS41ODZTMiAxOC44ODYgMiAxN1pNMiA2YzAtMS44ODYgMC0yLjgyOC41ODYtMy40MTRTNC4xMTQgMiA2IDJoMTJjMS44ODYgMCAyLjgyOCAwIDMuNDE0LjU4NlMyMiA0LjExNCAyMiA2czAgMi44MjgtLjU4NiAzLjQxNFMxOS44ODYgMTAgMTggMTBINmMtMS44ODYgMC0yLjgyOCAwLTMuNDE0LS41ODZTMiA3Ljg4NiAyIDZaIiAvPgoJCTxwYXRoIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgZD0iTTExIDZoN002IDZoMm0zIDExaDdNNiAxN2gyIiAvPgoJPC9nPgo8L3N2Zz4K", label: "운영 백엔드", pos: "t", h: "60", constraint: "on"}
    admin:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9Im5vbmUiPgoJCTxwYXRoIGQ9Ik0yIDRoMjB2Nkgyem0yMCAxNkgyVjEwaDIweiIgLz4KCQk8cGF0aCBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLWxpbmVjYXA9InNxdWFyZSIgc3Ryb2tlLXdpZHRoPSIyIiBkPSJNMjIgMjBWNEgydjE2bTIwIDBIMm0yMCAwVjEwSDJ2MTAiIC8+CgkJPHBhdGggc3Ryb2tlPSJjdXJyZW50Q29sb3IiIHN0cm9rZS1saW5lY2FwPSJzcXVhcmUiIHN0cm9rZS13aWR0aD0iMiIgZD0iTTYgMTRoMTBNNi4wMDQgNy4wMDRINlY3bTQuMDA0LjAwNEgxMFY3bTQuMDA0LjAwNEgxNFY3IiAvPgoJPC9nPgo8L3N2Zz4K", label: "어드민 툴", pos: "t", h: "60", constraint: "on"}
    user_d:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIwLjk0ZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMTUgMTYiPgoJPHBhdGggZD0iTTAgMGgxNXYxNkgweiIgZmlsbD0ibm9uZSIgLz4KCTxwYXRoIGZpbGw9ImN1cnJlbnRDb2xvciIgZD0iTTcuNSA3YTIuNSAyLjUgMCAwIDEgMC01YTIuNSAyLjUgMCAwIDEgMCA1bTAtNEM2LjY3IDMgNiAzLjY3IDYgNC41UzYuNjcgNiA3LjUgNlM5IDUuMzMgOSA0LjVTOC4zMyAzIDcuNSAzIiAvPgoJPHBhdGggZmlsbD0iY3VycmVudENvbG9yIiBkPSJNMTMuNSAxMWMtLjI4IDAtLjUtLjIyLS41LS41cy4yMi0uNS41LS41cy41LS4yMi41LS41QTIuNSAyLjUgMCAwIDAgMTEuNSA3aC0xYy0uMjggMC0uNS0uMjItLjUtLjVzLjIyLS41LjUtLjVjLjgzIDAgMS41LS42NyAxLjUtMS41UzExLjMzIDMgMTAuNSAzYy0uMjggMC0uNS0uMjItLjUtLjVzLjIyLS41LjUtLjVBMi41IDIuNSAwIDAgMSAxMyA0LjVjMCAuNjItLjIyIDEuMTgtLjYgMS42MmMxLjQ5LjQgMi42IDEuNzYgMi42IDMuMzhjMCAuODMtLjY3IDEuNS0xLjUgMS41bS0xMiAwQy42NyAxMSAwIDEwLjMzIDAgOS41YzAtMS42MiAxLjEtMi45OCAyLjYtMy4zOGMtLjM3LS40NC0uNi0xLS42LTEuNjJBMi41IDIuNSAwIDAgMSA0LjUgMmMuMjggMCAuNS4yMi41LjVzLS4yMi41LS41LjVDMy42NyAzIDMgMy42NyAzIDQuNVMzLjY3IDYgNC41IDZjLjI4IDAgLjUuMjIuNS41cy0uMjIuNS0uNS41aC0xQTIuNSAyLjUgMCAwIDAgMSA5LjVjMCAuMjguMjIuNS41LjVzLjUuMjIuNS41cy0uMjIuNS0uNS41bTkgM2gtNmMtLjgzIDAtMS41LS42Ny0xLjUtMS41di0xQzMgOS41NyA0LjU3IDggNi41IDhoMmMxLjkzIDAgMy41IDEuNTcgMy41IDMuNXYxYzAgLjgzLS42NyAxLjUtMS41IDEuNW0tNC01QTIuNSAyLjUgMCAwIDAgNCAxMS41djFjMCAuMjguMjIuNS41LjVoNmMuMjggMCAuNS0uMjIuNS0uNXYtMUEyLjUgMi41IDAgMCAwIDguNSA5eiIgLz4KPC9zdmc+Cg==", label: "사용자 대시보드", pos: "t", h: "60", constraint: "on"}
    ml:::defClass@{ img: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjA0OCAyMDQ4Ij4KCTxwYXRoIGQ9Ik0wIDBoMjA0OHYyMDQ4SDB6IiBmaWxsPSJub25lIiAvPgoJPHBhdGggZmlsbD0iY3VycmVudENvbG9yIiBkPSJNMTk2OCAxMDk1cTM4IDM2IDU5IDg0dDIxIDEwMXQtMjAgOTl0LTU1IDgydC04MSA1NXQtMTAwIDIwcS0yMSAwLTQyLTNsLTQ3MSAyMzVxMSA2IDEgMTJ0MCAxMnEwIDUzLTIwIDk5dC01NSA4MnQtODEgNTV0LTEwMCAyMHEtNTIgMC05OC0yMHQtODItNTR0LTU2LTgxdC0yMS05OHYtMTNxMC02IDItMTRsLTQ3MS0yMzVxLTIxIDMtNDIgM3EtNTMgMC05OS0yMHQtODItNTV0LTU1LTgxdC0yMC0xMDBxMC03MSAzNi0xMzF0OTktOTRsMTc1LTY0MnEtNTQtNjktNTQtMTU3cTAtNTMgMjAtOTl0NTUtODJ0ODEtNTVUNTEyIDBxNjkgMCAxMjggMzR0OTQgOTRoNTgwcTM1LTYwIDk0LTk0dDEyOC0zNHE1MyAwIDk5IDIwdDgyIDU1dDU1IDgxdDIwIDEwMHEwIDQyLTEzIDgxdC0zOSA3M3ptLTQzMiAxODVxMC01NSAyMi0xMDV0NjQtODZsLTQ0OS0zMzdsLTY2MyA0OTdsMiAzMXpNNTEyIDUxMnEtNDcgMC05Mi0xN2wtMTQ0IDUzMHE1NSA1IDEwMyAzMXQ4MiA3MGw2MDYtNDU0bC0zNTAtMjYycS0zNyA0OC05MCA3NXQtMTE1IDI3bTEyNDEgNTE1cTgtMiAxOC0ydDE5LTFoMTBxNSAwIDEwIDFsLTE3Ny01MzJxLTQ5IDE5LTk3IDE5cS0yMCAwLTM5LTNsLTIxNyAxNjN6bS0yMTctODk5cS0yNyAwLTUwIDEwdC00MCAyN3QtMjggNDF0LTEwIDUwcTAgMjcgMTAgNTB0MjcgNDB0NDEgMjh0NTAgMTBxMjcgMCA1MC0xMHQ0MC0yN3QyOC00MXQxMC01MHEwLTI3LTEwLTUwdC0yNy00MHQtNDEtMjh0LTUwLTEwbS0yNTYgMTI4SDc2OGwtMiAzMWw0MDcgMzA1bDE5My0xNDVxLTQyLTM2LTY0LTg2dC0yMi0xMDVNNTEyIDEyOHEtMjcgMC01MCAxMHQtNDAgMjd0LTI4IDQxdC0xMCA1MHEwIDI3IDEwIDUwdDI3IDQwdDQxIDI4dDUwIDEwcTI3IDAgNTAtMTB0NDAtMjd0MjgtNDF0MTAtNTBxMC0yNy0xMC01MHQtMjctNDB0LTQxLTI4dC01MC0xME0xMjggMTI4MHEwIDI3IDEwIDUwdDI3IDQwdDQxIDI4dDUwIDEwcTI3IDAgNTAtMTB0NDAtMjd0MjgtNDF0MTAtNTBxMC0yNy0xMC01MHQtMjctNDB0LTQxLTI4dC01MC0xMHEtMjcgMC01MCAxMHQtNDAgMjd0LTI4IDQxdC0xMCA1MG04OTYgNjQwcTI3IDAgNTAtMTB0NDAtMjd0MjgtNDF0MTAtNTBxMC0yNy0xMC01MHQtMjctNDB0LTQxLTI4dC01MC0xMHEtMjcgMC01MCAxMHQtNDAgMjd0LTI4IDQxdC0xMCA1MHEwIDI3IDEwIDUwdDI3IDQwdDQxIDI4dDUwIDEwbTAtMzg0cTYzIDAgMTE5IDI5dDkyIDgybDM3NS0xODdxLTExLTEyLTIxLTI1dC0xOS0yN0g0NzhxLTggMTQtMTggMjd0LTIyIDI1bDM3NSAxODdxMzUtNTIgOTEtODF0MTIwLTMwbTc2OC0xMjhxMjcgMCA1MC0xMHQ0MC0yN3QyOC00MXQxMC01MHEwLTMzLTE2LTYydC00NC00NmwtMSAxbC0xLTFsMS0xcS0zMi0xOS02Ny0xOXEtMjcgMC01MCAxMHQtNDAgMjd0LTI4IDQxdC0xMCA1MHEwIDI3IDEwIDUwdDI3IDQwdDQxIDI4dDUwIDEwIiAvPgo8L3N2Zz4K", label: "ML 엔진", pos: "t", h: "60", constraint: "on"}

    classDef defClass fill:#ffffff, stroke:#ffffff
    style spot stroke:#000000,stroke-width:2px,rx:4px
    style cloud stroke:#000000,stroke-width:2px,rx:4px
    style enduser stroke:#000000,stroke-width:2px,rx:4px
    style infra1 stroke:#000000,stroke-width:2px,rx:4px
    style infra2 stroke:#000000,stroke-width:2px,rx:4px
    style infra3 stroke:#000000,stroke-width:2px,rx:4px
    style infra4 stroke:#000000,stroke-width:2px,rx:4px
    style infra5 stroke:#000000,stroke-width:2px,rx:4px
    style infra_mqtt stroke:#000000,stroke-width:2px,rx:4px

    direction LR
    %% 연결 구성
    subgraph spot ["현장"]
        direction LR
        sensor_a <-. "오디오 업링크 + 명령 다운링크" .-> server
        sensor_b <-. "오디오 업링크 + 명령 다운링크" .-> server
        sensor_c <-. "오디오 업링크 + 명령 다운링크" .-> server
        sensor_d <-. "오디오 업링크 + 명령 다운링크" .-> server
    end

    subgraph cloud ["클라우드"]
        direction LR
        subgraph infra_mqtt [" "]
            mqtt
        end
        subgraph infra1 [" "]
            direction LR
            ml["ML 엔진 : 설계 논의 필요(TBD)"]
            data_backend
        end
        subgraph infra2 [" "]
            control_backend
        end
        subgraph infra3 [" "]
            direction TB
            storage
            db
        end
        subgraph infra4 [" "]
            direction LR
            serving_backend
        end
        subgraph infra5 [" "]
            direction LR
            ops_backend
        end

        %% 클라우드 내부 연결
        infra_mqtt <-."상태/명령/파라미터/presigned 중계".-> infra2
        infra2 -."상태·메타·파라미터 기록".-> db
        infra2 -."처리 트리거".-> infra1
        infra1 <-."오디오 read / 결과 write".-> infra3
        infra3 -."조회(readonly)".-> infra4
        infra3 <-."조회 / 파라미터 write".-> infra5
    end

    subgraph enduser ["엔드유저"]
        admin
        user_d
    end

    %% 영역 간 연결
    server <=="상태·파라미터·presigned 요청/응답 + 제어 명령"==> infra_mqtt
    server =="대용량 오디오 업로드(presigned)"==> storage
    infra4 <=="API"==> user_d
    infra5 <=="API"==> admin
```

- [인프라 구성도(png 파일) 다운로드](https://github.com/signal-craft-dev-team/dev-okr-repository/blob/main/images/infra/260708_infra_%E1%84%80%E1%85%AE%E1%84%89%E1%85%A5%E1%86%BC.png)

---
### 2. 아키텍쳐 설명
- 엣지 센서 : 설비에 직접 부착된 센서는 설비의 소리를 마이크를 통해 버퍼로 저장하고, 이 버퍼의 헤더에 WAV형식의 헤더 값을 추가해서 엣지 서버로 보내게 된다.
- 엣지 서버 : 현장의 센서와 클라우드 사이에 다리 역할을 하는 PC로, 오디오 수집에 대한 스케쥴링과 오디오 수집 시간을 클라우드 DB에서 읽어서 센서로 내려보낸다.
- 클라우드 : 현장의 서버와 통신하면서 오디오를 수집하고, 수집 상태를 기록한다. 루프 시작전 Cloud Storage(=AWS S3)에서 Presigned URL을 발급받고,<br>
           이걸 엣지 서버로 내려서 엣지 서버가 오디오를 스토리지로 바로 전송할수 있도록 한다.

---
### 3. 구성 연결 상세

| 연결 | 표기 | 설명 |
|------|------|------|
| 엣지 센서 ↔ 엣지 서버 | 점선·양방향 (영역 내) | 오디오/결과 업링크 + 설정·명령 다운링크 |
| 엣지 서버 ↔ MQTT | 실선·양방향 (영역 간) | 상태·파라미터·presigned 요청/응답 + 제어 명령 |
| 엣지 서버 → 스토리지 | 실선·단방향 (영역 간) | presigned URL로 대용량 오디오 **직접** 업로드 |
| MQTT ↔ 컨트롤 백엔드 | 점선·양방향 | 상태/명령/파라미터/presigned 중계 |
| 컨트롤 백엔드 → DB | 점선·단방향 | 상태·메타데이터·파라미터 기록 |
| 컨트롤 백엔드 → 데이터 백엔드 | 점선·단방향 | 오디오 처리 트리거 |
| 데이터 백엔드 ↔ 스토리지·DB | 점선·양방향 | 오디오 read / 처리 결과 write |
| 스토리지·DB → 서빙 백엔드 | 점선·단방향 | 조회 (readonly) |
| 스토리지·DB ↔ 운영 백엔드 | 점선·양방향 | 조회 + 파라미터 기록 |
| 서빙 백엔드 ↔ 사용자 대시보드 | 실선·양방향 (영역 간) | 조회 API |
| 운영 백엔드 ↔ 어드민 툴 | 실선·양방향 (영역 간) | 조회·운영 API |

---

### 4. 주요 데이터 흐름

**4-1. 파라미터 조회 (제어, pull 모델)**
```
어드민 → 운영 BE → DB(파라미터 테이블 write)
엣지 서버 ──(녹음 전 MQTT 조회)──> 컨트롤 BE ──(DB read)──> 파라미터 응답
   → 갱신 여부에 따라 엣지 동작 결정
```

**4-2. 오디오 수집·처리**
```
엣지 → (MQTT) presigned URL 요청 → 컨트롤 BE 발급
엣지 → 스토리지 직접 업로드(HTTPS, presigned)
엣지 → (MQTT) 업로드 완료·메타 발행 → 컨트롤 BE → DB 메타 write
컨트롤 BE → 데이터 BE 처리 트리거 → 스토리지 read → 결과 DB write
```
