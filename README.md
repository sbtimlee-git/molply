# MolPly — 2D Chemical Structure Editor

- **Live Web App**: https://sbtimlee-git.github.io/molply-public/
- **Windows Desktop Download (`.exe`)**: https://github.com/sbtimlee-git/molply-public/releases/tag/windows-latest
- **버그 제보 / 피드백 (Issues)**: https://github.com/sbtimlee-git/molply-public/issues

웹 브라우저 및 Windows 데스크톱에서 바로 사용할 수 있는 2D 화학 구조 에디터 **MolPly**의 공식 배포 저장소입니다.

## 주요 기능

- **스마트 결합선 · 입체화학 그리기**: 단일/이중/삼중결합, Wedge/Dash, 120° 자동 지그재그 연장, 15° 각도 스냅, 분자별 `(R)`/`(S)` · `(E)`/`(Z)` · 카이랄 별표(`*`) 표시
- **118원소 주기율표 · 작용기 · 스캐폴드**: 118원소 전체 지원, 원자가 기반 수소(H) 자동 조정, 18종 작용기 프리셋, 고리 9종 및 의약화학 헤테로고리 스캐폴드 10종
- **편집 · 반응식 주석**: 우클릭 지우개 토글, 개별/사각/자유형 선택, 회전·반전·부분 크기 조절·색상 변경, 리치 텍스트(`CH₂` 화학식 자동 서식), 직선/점선/곡선·반화살표
- **실시간 분자 물성 & 내보내기**: 분자식, 분자량(MW), 정확 질량, `cLogP`, `TPSA`, `HBD/HBA`, Lipinski Rule of 5, Isomeric SMILES, 수동 **IUPAC / CAS** 조회, SMILES·MOL·SDF·CDXML·JSON·PNG/SVG 지원
- **Windows 데스크톱 앱 (`MolPly-Windows-Portable.exe` / `MolPly-Windows-Setup.exe`)**: PowerPoint 양방향 `Ctrl+C`/`Ctrl+V` 순수 벡터(EMF) 복사·붙여넣기 지원

## 보안 및 로컬 처리 (Local-Only Privacy)

- 모든 분자 드로잉, 입체화학 판별, 2D 구조 정리, SMILES/MOL 변환, 분자량·cLogP·TPSA·Ro5 계산은 **100% 사용자 기기 내부에서만 수행**되며 그린 구조가 외부 서버로 자동 전송되지 않습니다.
- **IUPAC / CAS 조회** 및 **PubChem 화합물 검색** 기능은 사용자가 해당 조회 버튼을 **직접 클릭한 경우에만** 외부 공개 API(PubChem / NIH CACTUS)로 요청합니다.

## 라이선스 및 오픈소스 고지

- **License**: [MIT License](./LICENSE)
- **Open-Source Notices**: [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)
