# 3D TEE Valve Measurement Engine Spec

## 1. 목적

본 문서는 3D TEE 볼륨 데이터를 입력받아 mitral valve와 aortic valve의 segmentation 기반 morphology measurement와 Doppler 융합 기반 hemodynamic measurement를 산출하는 초음파 3D 엔진의 구현 스펙을 정의한다.

엔진의 목표는 다음과 같다.

- 표준화된 판막 geometry 추출
- cardiac phase별 안정적인 measurement 산출
- QC 및 재현성 확보
- anatomy와 hemodynamics를 분리된 층위로 보고
- 임상 해석 모듈과 연결 가능한 구조 제공

## 2. 시스템 범위

### 2.1 입력

- 필수
  - 3D TEE grayscale volume
  - ECG 또는 frame-level cardiac phase 정보
  - DICOM metadata
- 선택
  - 3D color Doppler volume
  - PW/CW Doppler derived measurements
  - BSA
  - 환자 demographic 정보

### 2.2 출력

- MV measurement set
- AV measurement set
- measurement별 QC status
- landmark/contour/mesh overlay
- report-ready structured result JSON
- optional PDF/HTML summary

## 3. 엔진 아키텍처

### 3.1 파이프라인

1. Input normalization
2. Cardiac phase detection
3. Valve localization
4. Segmentation
5. Landmark extraction
6. Surface/plane fitting
7. Measurement computation
8. QC and confidence scoring
9. Structured export

### 3.2 모듈 정의

| 모듈 | 기능 |
| --- | --- |
| Volume Preprocessor | resampling, orientation normalization, denoising, cropping |
| Phase Selector | end-systole, mid-systole, mid-diastole frame 선택 |
| MV Segmentation | annulus, AML, PML, coaptation 관련 구조 segmentation |
| AV Segmentation | annulus, cusp, LVOT, root 관련 구조 segmentation |
| Landmark Engine | commissure, leaflet insertion, free edge, coaptation point 추출 |
| Geometry Engine | plane fitting, centerline 생성, cross-section 생성, mesh metric 계산 |
| Hemodynamic Fusion | Doppler 값과 geometry를 결합하여 EROA, AVA_eff 등 계산 |
| QC Engine | 입력 품질 및 계산 신뢰도 평가 |
| Report Formatter | 결과를 표준 schema와 문서 형태로 출력 |

## 4. 좌표계 및 기본 정의

### 4.1 좌표계

- 모든 계산은 patient-based 3D Cartesian coordinate에서 수행한다.
- volume orientation은 DICOM 기준으로 정규화한다.
- valve 중심 local coordinate를 별도로 생성한다.

### 4.2 공통 기하 정의

- `annular contour`: leaflet hinge point를 연결한 폐곡선
- `annular plane`: annular contour에 대한 least-squares best-fit plane
- `centerline`: valve inflow-outflow 축을 나타내는 local axis
- `coaptation zone`: leaflet 또는 cusp가 접촉하는 표면 영역
- `orifice plane`: centerline에 직교하며 valve opening을 자르는 단면 plane

## 5. 입력 요구사항

### 5.1 영상 품질 최소 요건

- 판막 전체가 volume 안에 포함되어야 함
- annulus와 leaflet insertion이 식별 가능해야 함
- frame rate 또는 temporal sampling이 systole/diastole 구분 가능 수준이어야 함
- stitch artifact가 measurement 영역을 심하게 교란하지 않아야 함

### 5.2 권장 해상도

- isotropic 또는 near-isotropic resampling 지원
- voxel spacing과 temporal spacing을 metadata로 보존

## 6. Segmentation 사양

### 6.1 Mitral segmentation target

- mitral annulus
- anterior mitral leaflet
- posterior mitral leaflet
- commissures
- coaptation line or coaptation zone

### 6.2 Aortic segmentation target

- aortic annulus
- left coronary cusp
- right coronary cusp
- non-coronary cusp
- LVOT
- sinus of Valsalva
- sinotubular junction

### 6.3 출력 형식

- binary mask
- triangulated mesh
- contour set
- landmark set
- voxel-wise confidence map optional

## 7. Landmark 정의

### 7.1 Mitral landmarks

| Landmark | 정의 |
| --- | --- |
| anterior annular midpoint | annulus의 anterior fibrous portion 중심점 |
| posterior annular midpoint | annulus의 posterior midpoint |
| AL commissure | anterolateral commissural endpoint |
| PM commissure | posteromedial commissural endpoint |
| coaptation point | 대표 중심 coaptation point |
| AML free edge curve | AML 자유연 곡선 |
| PML free edge curve | PML 자유연 곡선 |

### 7.2 Aortic landmarks

| Landmark | 정의 |
| --- | --- |
| cusp nadirs | 각 cusp insertion의 최저점 |
| commissures | 인접 cusp 사이 교련점 |
| free-edge curve | 각 cusp 자유연 곡선 |
| central coaptation point | diastolic 중앙 coaptation point |
| STJ reference points | STJ contour 상 대표점 |

## 8. Cardiac phase 정의

| Phase | 정의 | 주요 measurement |
| --- | --- | --- |
| End-systole | LV cavity가 가장 작거나 valve tethering/coaptation 평가에 적합한 frame | MV coaptation, tenting, annular geometry |
| Mid-systole | AV opening이 최대에 가까운 frame | AVA, LVOT area, annulus sizing |
| Mid-diastole | MV opening 평가에 적합한 frame | MVA, leaflet thickness, commissural fusion |
| End-diastole | 필요시 leaflet baseline geometry 참고 frame | supplementary morphology |

엔진은 자동 phase detection을 기본으로 하되, 수동 override를 지원해야 한다.

## 9. Measurement 계산 사양

### 9.1 Mitral geometry

| Measurement | Phase | 알고리즘 |
| --- | --- | --- |
| AP diameter | end-systole | anterior/posterior midpoint 간 Euclidean distance |
| Commissural diameter | end-systole | AL-PM 간 Euclidean distance |
| Annular perimeter | end-systole | ordered contour arc length |
| Annular projected area | end-systole | annular contour를 best-fit plane에 투영 후 polygon area |
| Annular 3D area | end-systole | triangulated annular surface area |
| Annular height | end-systole | annular points의 plane signed distance range |
| Leaflet area | end-systole 또는 mid-diastole | leaflet mesh surface area |
| Coaptation length | end-systole | 중심 단면 또는 전체 contact line length |
| Coaptation area | end-systole | leaflet 간 거리 threshold 기반 contact area |
| Tenting height | mid-systole | coaptation point와 annular plane 간 수직 거리 |
| Tenting area | mid-systole | long-axis plane에서 annular plane과 leaflet contour 사이 면적 |
| Tenting volume | mid-systole | annular plane과 leaflet surface 사이 체적 |
| Anatomic MVA | mid-diastole | valve axis 직교 다중단면 중 최소 area |
| Commissural fusion extent | mid-diastole | commissural line에서 분리되지 않은 segment 길이 또는 비율 |

### 9.2 Aortic geometry

| Measurement | Phase | 알고리즘 |
| --- | --- | --- |
| Annulus max/min diameter | mid-systole | annular contour principal axis 기반 diameter 산출 |
| Annulus perimeter | mid-systole | contour arc length |
| Annulus area | mid-systole | hinge-point contour polygon area |
| LVOT area | mid-systole | centerline 직교 단면 area |
| Anatomic AVA | mid-systole | systolic orifice plane 탐색 후 최소 orifice area |
| Cusp geometric height | diastole | nadir insertion부터 free edge까지 geodesic length |
| Free-edge length | diastole | free-edge curve arc length |
| Effective height | diastole | annular plane에서 cusp reference까지 수직 거리 |
| Coaptation height | diastole | central coaptation zone의 수직 높이 |
| Coaptation length | diastole | cusp contact length |
| Sinus diameter | diastole | sinus level 직교 단면에서 max/min/mean diameter |
| STJ diameter | diastole | STJ level 직교 단면에서 max/min/mean diameter |

### 9.3 Hemodynamic fusion

| Measurement | 입력 | 공식 |
| --- | --- | --- |
| Effective AVA | LVOT area, VTI_LVOT, VTI_AV | `AVA_eff = A_LVOT × VTI_LVOT / VTI_AV` |
| DVI | VTI 또는 velocity | `DVI = VTI_LVOT / VTI_AV` |
| MR EROA | RVol, VTI_MR | `EROA = RVol / VTI_MR` |
| MR RVol | EROA, VTI_MR 또는 stroke volume difference | `RVol = EROA × VTI_MR` |
| MR RF | RVol, SV_MV | `RF = RVol / SV_MV` |
| AR EROA | RVol, VTI_AR | `EROA = RVol / VTI_AR` |
| AR RVol | EROA, VTI_AR 또는 stroke volume difference | `RVol = EROA × VTI_AR` |
| AR RF | RVol, total SV | `RF = RVol / total SV` |

## 10. QC 규칙

### 10.1 입력 QC

- valve crop completeness
- annulus visibility
- leaflet edge sharpness
- temporal phase certainty
- dropout or shadow overlap
- stitch artifact severity

### 10.2 계산 QC

- annular contour closure 여부
- self-intersecting mesh 여부
- plane fitting residual
- coaptation zone continuity
- physiologic range check
- frame-to-frame stability

### 10.3 결과 상태

| 상태 | 의미 |
| --- | --- |
| Pass | 자동 계산 신뢰 가능 |
| Review | 사람이 overlay 확인 필요 |
| Fail | 수치 비표시 또는 재측정 권고 |

## 11. 신뢰도 점수

각 measurement에는 `0.0-1.0` confidence score를 부여한다. score는 다음 요소를 조합해 계산한다.

- segmentation probability
- landmark localization stability
- local image quality
- adjacent-frame consistency
- physiologic plausibility

예시:

`confidence = w1*seg + w2*landmark + w3*quality + w4*temporal + w5*plausibility`

## 12. 결과 데이터 스키마

```json
{
  "study_id": "string",
  "valves": {
    "mitral": {
      "phase": {
        "end_systole_frame": 0,
        "mid_systole_frame": 0,
        "mid_diastole_frame": 0
      },
      "measurements": [
        {
          "name": "mitral_annular_ap_diameter",
          "value": 0.0,
          "unit": "mm",
          "source": "Seg",
          "phase": "end-systole",
          "confidence": 0.0,
          "qc": "Pass"
        }
      ]
    },
    "aortic": {
      "measurements": []
    }
  }
}
```

## 13. UI/리포트 요구사항

- anatomy measurement와 hemodynamic measurement를 분리된 섹션으로 표시
- 각 measurement에 phase와 source를 함께 표기
- 사용자가 contour, mesh, plane overlay를 on/off 할 수 있어야 함
- QC가 `Review` 또는 `Fail`이면 시각적 경고를 표시
- 해석 reference range와 실제 측정값을 같이 보여주되, 자동으로 최종 진단을 단정하지 않음

## 14. 개발 우선순위

### 14.1 MVP

- MV annulus geometry
- MV leaflet area
- MV coaptation/tenting
- Anatomic MVA
- AV annulus geometry
- LVOT area
- Anatomic AVA
- AV cusp geometry
- structured JSON export
- QC overlay

### 14.2 V2

- 3D color 기반 MR/AR VCA
- 자동 phase refinement
- serial comparison
- BSA indexing

### 14.3 V3

- Doppler fusion
- multiparametric severity suggestion
- intervention planning module

## 15. 검증 계획

### 15.1 기술 검증

- intra-observer variability
- inter-observer variability
- manual annotation 대비 Bland-Altman 분석
- repeated acquisition reproducibility

### 15.2 임상 검증

- expert 3D TEE measurement와 상관 분석
- surgical finding 또는 CT sizing과 비교
- disease subgroup별 성능 평가
  - degenerative MR
  - functional MR
  - rheumatic MS
  - AS
  - AR

## 16. 제외 범위

현재 버전에서 아래 항목은 기본 범위에서 제외한다.

- 최종 진단 자동화
- 치료 적응증 recommendation
- prosthetic valve 전용 분석
- congenital complex anatomy 전용 rule

## 17. 참고 문헌

- 2012 EAE/ASE Recommendations for Image Acquisition and Display Using Three-Dimensional Echocardiography
- 2017 ASE Recommendations for Noninvasive Evaluation of Native Valvular Regurgitation
- 2017 EACVI/ASE Focused Update on Aortic Stenosis
- 2020 ASE Guidelines for the Use of Transesophageal Echocardiography to Assist with Surgical Decision-Making in the Operating Room
- 2023 ASE Recommendations for the Use of Echocardiography in the Evaluation of Rheumatic Heart Disease
