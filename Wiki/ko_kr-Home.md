# Vanilla Outsider: Biome Scale 공식 위키

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> [!IMPORTANT]
> 📌 **저장소 소스 코드 면책 조항**: 본 위키의 문서는 CurseForge 및 Modrinth의 공개 릴리스 빌드보다 앞선 최신 개발 커밋이나 개발 중인 기능이 포함될 수 있는 **저장소의 현재 소스 코드 상태**를 반영합니다.

---

## 🌍 바이옴 스케일 문서 센터에 오신 것을 환영합니다

**Vanilla Outsider: Biome Scale**은 최신 Minecraft Fabric 환경을 위해 설계된 가볍고 수학적으로 정교한 월드 생성 개선 모드입니다. 월드 생성 중 멀티 노이즈(Multi-Noise) 기후 좌표 샘플러를 가로채 바닐라 노이즈 수식을 변경하거나 인공 바이옴을 추가하지 않고도 유기적으로 바이옴 경계를 확장합니다.

사바나, 악지(메사), 어두운 숲, 눈 덮인 평원이 불과 수백 블록 간격으로 어지럽게 뒤섞이는 악명 높은 "과일 샐러드" 바이옴 혼잡 문제를 해결하여 노이즈 맵을 확장하고 사실적이고 광활한 대륙 단위 바이옴을 형성합니다.

```
+-----------------------------------------------------------------------------------+
|                        VANILLA OUTSIDER: BIOME SCALE                              |
|                                                                                   |
|     바닐라 생성 (바이옴 과밀 및 잦은 파편화)          스케일 확장 후 (광활한 대륙 바이옴)     |
|   +----+----+----+----+----+----+----+----+    +----------------------------------+  |
|   | 사 | 평 | 정 | 악 | 눈 | 숲 | 사 | 늪 |    |                                  |  |
|   +----+----+----+----+----+----+----+----+    |                                  |  |
|   | 평 | 정 | 사 | 타 | 숲 | 사 | 사 | 평 |    |               사막               |  |
|   +----+----+----+----+----+----+----+----+    |            (x2.0 - x4.0)         |  |
|   | 악 | 사 | 눈 | 늪 | 평 | 숲 | 정 | 악 |    |                                  |  |
|   +----+----+----+----+----+----+----+----+    +----------------------------------+  |
+-----------------------------------------------------------------------------------+
```

---

## 🧭 버전 선택 포털

| 대상 버전 | 세대 구분 | 지원 상태 | Fabric Loader | Fabric API | Java 런타임 | 바로가기 포털 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Minecraft 26.1** | 모던 표준 | 🟢 공식 릴리스 | `>=0.19.1` | `0.145.4+26.1.2` | Java 25 | [[👉 MC 26.1 문서|ko_kr-26.1-Home]] |
| **Minecraft 26.3** | 선도 스냅숏 | 🟡 패리티 아카이브 | `>=0.19.3` | `0.156.1+26.3` | Java 25 | [[👉 MC 26.3 문서|ko_kr-26.3-Home]] |

---

## ⚡ 핵심 기술 사양

1. **순수 좌표 확장 ($\mathcal{O}(1)$ 실행 시간)**:
   - `MultiNoiseBiomeSource.getNoiseBiome` 내부에서 좌표 $x' = \lfloor x / S \rfloor$ 및 $z' = \lfloor z / S \rfloor$를 직접 변환.
   - 바이옴 샘플링 중 가비지 컬렉터(GC) 힙 메모리 **0바이트 할당**.
2. **범용 동적 게임 규칙 (GameRules)**:
   - **DasikLibrary**의 `DynamicGameRuleManager`를 기반으로 `biome_scale:biome_scale` 네임스페이스에 등록.
   - 서버 재시작 없이 인게임 명령어 `/gamerule biome_scale:scale_modifier <값>`으로 실시간 배율 조정.
3. **외부 모드 바이옴 완벽 호환**:
   - 개별 바이옴 레지스트리 상단에서 좌표 변환이 이루어지므로 Terralith, Biomes O' Plenty 등 모든 타사 월드 생성 모드가 자동으로 확장됩니다.
4. **보로노이(Voronoi) 셀 경계 보존**:
   - 기후 매개변수의 연속 필드를 확장하여 청크 경계에서 부드럽고 유기적인 전환을 보장합니다.

---

## 📚 개발자 및 서버 관리자 가이드

* [[버전 호환성 매트릭스|ko_kr-Version-Compatibility]] — 지원 수명 주기, 툴체인 및 Java 요구 사양.
* [[개발자 환경 구축 및 빌드 가이드|ko_kr-Developer-Setup-and-Building]] — JDK 25 환경 설정, Loom Gradle 빌드 명령어 및 테스트.

---

## ⚖️ 저작권 및 라이선스

* **수석 설계자 및 개발자**: **Dasik (Rifaditya)**
* **라이선스**: [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html)
* **프로젝트 저장소**: [Vanilla-Outsider-Biome-Scale](https://github.com/Rifaditya/Vanilla-Outsider-Biome-Scale)
