# 3D TEE 기반 Mitral/Aortic Valve Measurement 정의서

## 1. 문서 목적

본 문서는 3D TEE 볼륨 데이터와 segmentation 결과를 기반으로, 초음파 3D 엔진에서 제공할 수 있는 mitral valve(MV) 및 aortic valve(AV) measurement 항목을 표준화하기 위해 작성되었다. 항목 선정은 ASE/EAE/EACVI 계열 가이드라인과 수술/시술 planning 관점에서 반복적으로 사용되는 지표를 중심으로 하였으며, 각 measurement에 대해 다음을 명시한다.

- 이름
- 명확한 해부학적 또는 혈역학적 정의
- 임상적 중요성
- 수학적 계산 방법
- 필요한 입력 데이터

본 문서의 목적은 "엔진이 어떤 값을 계산할 것인가"를 정의하는 것이며, 해석 보고서의 최종 중증도 판단은 별도의 multiparametric clinical rule에 의해 수행되어야 한다.

## 2. 범위

- 입력 데이터
  - 3D TEE grayscale volume
  - cardiac phase 정보(최소한 end-systole, mid-systole, mid-diastole)
  - MV/AV annulus 및 leaflet segmentation
- 선택적 추가 입력
  - 3D color Doppler volume
  - PW/CW Doppler 기반 velocity, VTI, gradient
  - BSA
- 대상 판막
  - Mitral valve
  - Aortic valve

## 3. 데이터 등급 정의

| 등급 | 의미 |
| --- | --- |
| `Seg` | 3D grayscale segmentation만으로 계산 가능 |
| `Seg + 3D Color` | 3D color Doppler segmentation 또는 jet segmentation 필요 |
| `Seg + Doppler` | PW/CW Doppler 또는 color Doppler 수치가 추가로 필요 |

## 4. Measurement 목록

### 4.1 Mitral Valve

| 이름 | 입력 | 정의 | 임상적 중요성 | 수학적 계산 |
| --- | --- | --- | --- | --- |
| Mitral annular AP diameter | `Seg` | 승모판륜 best-fit plane에서 anterior midpoint와 posterior midpoint 사이의 거리 | 판륜 확장 및 기능성 MR의 형태학적 평가, annuloplasty sizing에 중요 | `D_AP = ||p_ant - p_post||` |
| Mitral commissural diameter | `Seg` | annular contour에서 anterolateral commissure와 posteromedial commissure 사이의 거리 | 판륜 형상 평가, repair planning, saddle geometry 분석에 중요 | `D_CC = ||p_AL - p_PM||` |
| Mitral annular perimeter | `Seg` | annular contour를 따라 한 바퀴 도는 곡선 길이 | ring sizing, annular remodeling 추적에 중요 | `P = Σ ||p(i+1) - p(i)||` |
| Mitral annular projected area | `Seg` | annular contour를 best-fit plane에 투영했을 때의 면적 | annular dilatation을 간단하고 재현성 있게 표현 | annular contour를 plane에 projection 후 polygon area 계산 |
| Mitral annular 3D surface area | `Seg` | saddle-shaped annulus 자체의 3D 표면적 | 평면 가정보다 실제 해부학 형상을 잘 반영 | annulus mesh triangulation 후 `A = Σ triangle area` |
| Mitral annular height | `Seg` | annulus 각 점의 best-fit plane에 대한 signed distance의 최대값과 최소값 차이 | saddle flattening은 MR 기전 및 repair durability와 관련 | `H = max(d_i) - min(d_i)` |
| Aorto-mitral angle | `Seg` | AV annulus plane normal과 MV annulus plane normal 사이의 각도 | LVOT geometry, SAM risk, mitral-aortic coupling 평가에 중요 | `θ = arccos(n_MV · n_AV)` |
| AML surface area | `Seg` | anterior mitral leaflet의 표면적 | leaflet redundancy, prolapse, tissue reserve 평가 | AML mesh의 triangle area 합 |
| PML surface area | `Seg` | posterior mitral leaflet의 표면적 | segmental prolapse 및 repair planning 평가 | PML mesh의 triangle area 합 |
| Total leaflet surface area | `Seg` | AML과 PML 표면적의 합 | leaflet tissue reserve와 annulus 대비 leaflet 부족/과잉 평가 | `A_total = A_AML + A_PML` |
| Coaptation length | `Seg` | 수축기 중심 단면 또는 지정된 commissural line에서 두 leaflet가 접촉하는 길이 | 유효한 판막 폐쇄 능력의 핵심 지표 | 특정 측정 평면에서 leaflet contact segment 길이 계산 |
| Coaptation area | `Seg` | 수축기 동안 leaflet 간 접촉 영역 면적 | MR risk 및 repair 결과 예측에 유용 | leaflet 간 최소 거리 `< ε` 인 영역의 면적 합 |
| Tenting height | `Seg` | mid-systole에서 mitral annular plane과 coaptation point 사이의 수직 거리 | secondary MR의 tethering 정도를 반영 | `H_tent = distance(coaptation point, annular plane)` |
| Tenting area | `Seg` | long-axis plane에서 annular plane과 leaflet systolic contour가 둘러싼 면적 | leaflet tethering의 강도를 직관적으로 표현 | 해당 2D plane에서 polygon area 계산 |
| Tenting volume | `Seg` | annular plane과 systolic leaflet surface가 둘러싼 체적 | 3D tethering burden의 정량화 | `V_tent = volume(enclosed surface)` |
| Anatomic MVA | `Seg` | mid-diastole leaflet tip level에서의 가장 작은 해부학적 승모판 개구 면적 | MS 중증도 평가의 기본 지표이며 3D planimetry가 유리 | valve axis에 직교하는 다중 단면 중 최소 orifice area 계산 |
| Commissural fusion extent | `Seg` | AL 및 PM commissure에서 leaflet separation이 소실된 길이 또는 비율 | rheumatic MS morphology 평가와 PBMV suitability 판단에 중요 | commissural line에서 fused segment 길이 또는 전체 길이 대비 비율 계산 |
| Leaflet thickness | `Seg` | leaflet의 국소 두께 또는 영역 평균 두께 | rheumatic thickening, degenerative change 평가에 중요 | 동일 위치 내/외면 사이의 local thickness 계산 후 평균 또는 최대값 보고 |
| 3D Vena Contracta Area for MR | `Seg + 3D Color` | MR jet의 가장 좁은 neck 단면적 | noncircular MR orifice에서 2D VC width보다 우수 | jet centerline에 직교하는 단면 중 최소 area |
| MR EROA | `Seg + Doppler` | 실제 역류 유효 개구 면적 | MR lesion severity를 직접 반영 | `EROA = RVol / VTI_MR` 또는 3D VCA 근사 사용 |
| MR Regurgitant Volume | `Seg + Doppler` | 한 심주기 동안 LA로 역류한 혈액량 | chamber overload 및 중증도 평가에 중요 | `RVol = EROA × VTI_MR` 또는 `SV_MV - SV_forward` |
| MR Regurgitant Fraction | `Seg + Doppler` | 전체 승모판 통과량 대비 역류량의 비율 | volume overload 정도를 표준화하여 비교 가능 | `RF = RVol / SV_MV` |

### 4.2 Aortic Valve

| 이름 | 입력 | 정의 | 임상적 중요성 | 수학적 계산 |
| --- | --- | --- | --- | --- |
| Aortic annulus max diameter | `Seg` | 수축기 annulus plane에서 타원 장축 방향 직경 | TAVR/surgical sizing, annulus 비원형성 평가에 중요 | annular contour principal axis 기반 최대 직경 |
| Aortic annulus min diameter | `Seg` | 수축기 annulus plane에서 타원 단축 방향 직경 | continuity equation 및 device sizing 오차 감소에 중요 | annular contour principal axis 기반 최소 직경 |
| Aortic annulus perimeter | `Seg` | annulus hinge-point contour의 전체 길이 | prosthesis sizing의 기본 지표 | contour length 계산 |
| Aortic annulus area | `Seg` | annulus hinge-point contour로 정의되는 plane area | 장치 선택 및 root geometry 평가에 중요 | contour polygon area |
| LVOT area | `Seg` | annulus 직하방 또는 guideline-defined level에서의 LVOT 단면적 | continuity equation 정확도 향상에 중요 | LVOT centerline 직교 단면 area |
| Anatomic AVA | `Seg` | 수축기 aortic valve의 가장 좁은 해부학적 개구 면적 | AS 중증도 평가의 해부학적 지표 | systolic multi-planar planimetry로 최소 orifice area 산출 |
| Effective AVA by continuity equation | `Seg + Doppler` | 유량 보존을 이용하여 계산한 유효 대동맥판 면적 | AS 평가에서 가장 표준적인 정량 지표 중 하나 | `AVA_eff = A_LVOT × VTI_LVOT / VTI_AV` |
| Dimensionless Velocity Index | `Seg + Doppler` | LVOT와 AV 사이 velocity 또는 VTI 비 | LVOT area 오차에 덜 민감한 AS 지표 | `DVI = VTI_LVOT / VTI_AV` 또는 `Vmax_LVOT / Vmax_AV` |
| Cusp geometric height | `Seg` | 각 cusp의 nadir insertion부터 free edge까지의 실제 leaflet 길이 | AV repairability 및 leaflet tissue adequacy 판단에 중요 | leaflet surface 상 geodesic distance |
| Free-edge length | `Seg` | 각 cusp 자유연의 곡선 길이 | cusp asymmetry, prolapse, repair planning에 유용 | 자유연 curve length 계산 |
| Effective height | `Seg` | annular plane에서 cusp coaptation/free margin reference까지의 수직 거리 | cusp prolapse 탐지와 repair durability 평가에 중요 | `eH = perpendicular distance(reference point, annular plane)` |
| Coaptation height | `Seg` | 이완기 central coaptation zone의 높이 | AR recurrence risk와 관련 | central long-axis 기준 coaptation zone의 수직 높이 측정 |
| Coaptation length | `Seg` | cusp들이 서로 접촉하는 길이 | valve competence 평가 | contact line 또는 central plane contact segment 길이 |
| Sinus of Valsalva diameter | `Seg` | sinus level의 대표 직경 또는 평균 직경 | root dilatation에 의한 AR mechanism 평가 | centerline 직교 단면에서 max/min/mean diameter 계산 |
| Sinotubular junction diameter | `Seg` | STJ level의 대표 직경 또는 평균 직경 | STJ dilatation은 cusp malcoaptation과 AR 원인이 됨 | STJ 단면에서 diameter 계산 |
| 3D Vena Contracta Area for AR | `Seg + 3D Color` | AR jet의 가장 좁은 neck 단면적 | eccentric AR에서 2D width보다 우수한 형상 반영 | jet centerline 직교 단면 중 최소 area |
| AR EROA | `Seg + Doppler` | 대동맥판 역류 유효 개구 면적 | AR lesion severity를 직접 반영 | `EROA = RVol / VTI_AR` 또는 3D VCA 근사 사용 |
| AR Regurgitant Volume | `Seg + Doppler` | 한 심주기 동안 LV로 역류한 혈액량 | LV volume overload와 수술 시점 판단에 중요 | `RVol = EROA × VTI_AR` 또는 `SV_total - SV_forward` |
| AR Regurgitant Fraction | `Seg + Doppler` | 전체 박출량 대비 역류량 비율 | 환자 간 비교와 추적관찰에 중요 | `RF = RVol / total stroke volume` |

## 5. 제품 제공 우선순위

### 5.1 Phase 1: Segmentation 기반 핵심 morphology

다음 항목은 3D grayscale segmentation만으로 구현 가능하며, 우선 도입 대상으로 적합하다.

- MV annular AP diameter
- MV commissural diameter
- MV annular perimeter
- MV annular projected area
- MV annular 3D surface area
- MV annular height
- AML/PML/total leaflet area
- MV coaptation length
- MV tenting height, area, volume
- Anatomic MVA
- Commissural fusion extent
- AV annulus max/min diameter
- AV annulus perimeter
- AV annulus area
- LVOT area
- Anatomic AVA
- Cusp geometric height
- Free-edge length
- Effective height
- Coaptation height/length
- Sinus of Valsalva diameter
- STJ diameter

### 5.2 Phase 2: Color Doppler 기반 regurgitation geometry

- MR 3D VCA
- AR 3D VCA

### 5.3 Phase 3: Doppler 융합 기반 hemodynamic severity

- MR EROA, regurgitant volume, regurgitant fraction
- Effective AVA by continuity equation
- DVI
- AR EROA, regurgitant volume, regurgitant fraction

## 6. 해석상 주의사항

- MR과 AR의 최종 중증도 판정은 단일 measurement로 확정하지 않는다.
- ASE 가이드라인에 따라 regurgitation severity는 qualitative, semiquantitative, quantitative parameter를 종합한 multiparametric interpretation이 필요하다.
- 3D segmentation으로 계산한 "anatomic area"와 Doppler 기반 "effective orifice area"는 동일 개념이 아니므로 별도로 표기해야 한다.
- MV와 AV annulus는 일반적으로 비원형이므로, 단일 diameter만 제공하기보다 area, perimeter, max/min diameter를 함께 제공하는 것이 바람직하다.
- leaflet thickness는 image resolution과 speckle/noise의 영향을 크게 받으므로 QC flag를 반드시 동반해야 한다.

## 7. 권장 표기 규칙

| 항목 | 권장 표기 |
| --- | --- |
| 길이 | mm |
| 면적 | mm^2 또는 cm^2 |
| 체적 | mL 또는 mm^3 |
| 각도 | degree |
| 비율 | % 또는 unitless |
| phase | `end-systole`, `mid-systole`, `mid-diastole` 명시 |
| source | `Seg`, `Seg+3D Color`, `Seg+Doppler` 명시 |

## 8. 대표 임상 해석 reference

아래 수치는 엔진 계산값 자체가 아니라 임상 해석의 대표 reference 예시이다.

- Severe rheumatic MS: `MVA <= 1.5 cm^2`
- Severe AS 의심: `AVA < 1.0 cm^2`, `indexed AVA < 0.6 cm^2/m^2`
- Severe AR 참고 지표: `RVol >= 60 mL`, `RF >= 50%`, `EROA >= 0.30 cm^2`

MR의 경우 3D VCA와 EROA는 유용하나, 실제 제품에서는 다른 Doppler 및 chamber remodeling 정보와 함께 종합 해석하도록 설계해야 한다.

## 9. 참고 가이드라인

- 2012 EAE/ASE Recommendations for Image Acquisition and Display Using Three-Dimensional Echocardiography
- 2017 ASE Recommendations for Noninvasive Evaluation of Native Valvular Regurgitation
- 2017 EACVI/ASE Focused Update on Aortic Stenosis
- 2020 ASE Guidelines for the Use of Transesophageal Echocardiography to Assist with Surgical Decision-Making in the Operating Room
- 2023 ASE Recommendations for the Use of Echocardiography in the Evaluation of Rheumatic Heart Disease
