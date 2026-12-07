# Pixdup — Implementation Plan (v1.0)

> 기준 스펙: [SPEC.md](./SPEC.md)  
> 목표: 순수 Rust (`eframe/egui`) 기반 단일 포터블 `.exe` (`pixdup.exe`) 이미지 중복/유사 정리 데스크톱 앱 구현

---

## 1. 기술 스택 & 주요 Crate 구성

| 영역 | 선택 Crate / 기술 | 선정 이유 |
| --- | --- | --- |
| **GUI 프레임워크** | `eframe 0.38` + `egui 0.38` (`glow`) | 즉각 모드(Immediate Mode)로 **3단 뷰어·동시/개별 줌 캔버스·단축키** 구현이 간결하며, OpenGL(`glow`) 백엔드로 경량 단일 `.exe` 빌드 |
| **한글 폰트** | Windows 시스템 폰트 (`malgun.ttf` + `malgunbd.ttf`) | `.exe` 용량 증가 없이 한글 UI·파일명(Regular + Bold) 선명 렌더링 |
| **이미지 디코딩/해싱** | `image 0.25` + `sha2 0.11` | `JPG/PNG/WebP/GIF/BMP` 디코딩·리사이즈 및 자체 DCT `pHash` + `dHash` + 8방향 회전/반전 + `SHA-256` 구현 |
| **병렬 처리 / 탐색** | `rayon` + `walkdir` | 시스템 폴더(`@eaDir`, `#recycle` 등) 프루닝 탐색 및 병렬 해시 계산 |
| **로컬 캐시 / 세션** | `rusqlite 0.43` (`bundled`) + `serde` / `serde_json` | 외부 `sqlite3.dll` 없이 단일 `.exe` 내장. SQLite WAL 파일 단위 해시 캐시 및 `.pixdup.json` 세션 저장/불러오기 |
| **OS 연동 / 삭제** | `rfd` + `trash` + Win32 (`GetDriveTypeW`, `ShellExecuteW`, `explorer /select`) | 네이티브 폴더 선택, 로컬 휴지통 이동, 네트워크/UNC 드라이브 판별, 기본 뷰어 실행 및 탐색기 선택 열기 |

---

## 2. 모듈 & 디렉터리 구조

```text
Alldup/
├─ Cargo.toml
├─ SPEC.md
├─ PLAN.md
└─ src/
   ├─ main.rs            # 앱 부트스트랩 (Pixdup 창 설정, eframe 실행)
   ├─ models.rs          # ScanConfig, ImageRecord, DuplicateGroup, SimilarityEngine 트레이트
   ├─ hasher.rs          # SHA-256, 32x32 DCT pHash, 9x8 dHash, 8방향 회전/반전 유사도 계산
   ├─ cache.rs           # SQLite WAL 캐시 (%LOCALAPPDATA%\Pixdup\cache.db + Alldup 승계)
   ├─ scanner.rs         # 폴더 탐색(제외 필터), 병렬 해시, 중지 시 부분 캐시 저장
   ├─ grouper.rs         # Union-Find 그룹핑(임계값 변경 시 즉시 재그룹핑), ★ 추천 순위 정렬
   ├─ deleter.rs         # 로컬 휴지통 vs UNC/원격 드라이브 확인 후 삭제, 기준 폴더 잠금
   ├─ session.rs         # 정리 세션 JSON 저장/불러오기, 병렬 누락 파일 정리
   ├─ platform.rs        # Windows 탐색기 선택(/select raw_arg) 및 기본 앱 실행(ShellExecuteW)
   └─ ui/
      ├─ mod.rs          # 3단 패널, 2-track TextureManager, 포커스 복귀 동기화, 단축키
      ├─ theme.rs        # 다크/라이트 팔레트, R=2px 통일, spacing/padding 설정
      ├─ controls.rs     # 조건 설정·폴더 목록(100% 폭)·진행바·세션/테마/오류 버튼
      ├─ group_list.rs   # 좌측 결과 그룹 리스트 (Zebra 톤, 제3의 톤 하위 펼침)
      ├─ compare_view.rs # 중앙 1열 썸네일 목록 (크기 슬라이더, 더블클릭 실행)
      ├─ inspector.rs    # 우측 상세 정보 인스펙터 (★ Keep 대조, 동시/개별 줌·패닝)
      └─ dialogs.rs      # 삭제 확인 팝업 & 디코딩 오류 목록 모달
```

---

## 3. 핵심 설계 & 리스크 방어 포인트

1. **대용량(6만 장+) 메모리 & GPU 텍스처 안정화**:
   - 스캔 결과는 경로·해상도·해시 메타만 유지하고, 텍스처 로더(`TextureManager`)를 **그리드 썸네일(`512px`, 상한 320장)**과 **인스펙터 고해상도(`1800px`, 상한 10장)** 2트랙 + 4-워커 풀로 분리해 60장+ 대형 그룹에서도 무한 LRU 교체 루프 방지.
2. **동시/개별 Delta 줌 & 패닝**:
   - 카드별 `(zoom, pan_center)` 상태를 독립 저장하고, `[🔗 동시]` 모드에서는 줌 배율/정규화 팬 델타를 대조 카드에 동시 적용하며 `Shift+드래그/휠` 또는 `[🔓 개별]` 전환으로 크롭된 이미지 위치 보정 지원.
3. **SMB 네트워크 스캔 및 탐색기 실행 보완**:
   - 캐시 히트 시 파일 열기 생략, 스캔 스레드 6개 제한으로 NAS 디스크 스래싱 완화.
   - `GetDriveTypeW` + UNC 접두사로 매핑 네트워크 드라이브까지 감지해 확인 팝업 후 영구 삭제.
   - `explorer.exe`에 `raw_arg`로 `/select,"경로"`를 전달해 공백·UNC 경로 정상 선택.
4. **외부 뷰어 삭제 동기화**:
   - 창 포커스 복귀 시 현재 열린 그룹 항목만 `exists()` 검사해 외부에서 삭제된 파일을 자동 반영하고, 복귀 직후 `350ms`간 `Delete` 단축키를 차단.

---

## 4. 단계별 실행 마일스톤

- [x] **M0. 개발 환경 구축** *(`Rustup 1.29.3` / `rustc 1.100.1` + `VS 2022 Build Tools MSVC 14.44`)*
- [x] **M1. 코어 엔진 & 단위 테스트 (`hasher`, `cache`, `scanner`, `grouper`)**
- [x] **M2. 삭제 모듈 & 안전 가드 (`deleter`)**
- [x] **M3. `egui` 3단 UI, 세션 저장/열기, 테마/폴더 열기/외부 뷰어 연동**
- [x] **M4. 통합 검증 & v1.0 릴리즈 빌드** *(`cargo test --bin pixdup` 10건 통과, `target\release\pixdup.exe` 12.2 MB)*
