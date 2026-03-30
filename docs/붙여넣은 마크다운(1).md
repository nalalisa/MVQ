# 3D TEE Valve Measurement 상세 목록

작성일: 2026-03-30  
범위: 3D TEE 기반 mitral valve / aortic valve measurement  
기준: ASE/EAE/EACVI 가이드라인과 GE HealthCare, Philips의 공개 자료

## 1. 이 문서의 목적

이 문서는 3D TEE 심초음파 엔진에 넣을 measurement를 단순 나열하는 문서가 아니다. 각 measurement에 대해 아래 질문에 답하도록 정리했다.

- 이 measurement는 무엇을 뜻하는가
- 왜 임상적으로 측정해야 하는가
- segmentation 또는 Doppler로 어떻게 계산할 수 있는가
- ASE/EAE/EACVI 계열 문서에서 어떤 맥락으로 언급되는가
- 공개 자료 기준으로 GE HealthCare나 Philips가 실제로 제공한다고 확인되는가

중요한 해석 원칙은 다음과 같다.

- morphology 지표와 hemodynamic 지표는 분리해서 다뤄야 한다.
- regurgitation 중증도는 단일 수치로 확정하지 않고 multiparametric interpretation으로 해석해야 한다.
- anatomic valve area와 effective orifice area는 서로 다른 개념이므로 같은 줄에 섞지 않는다.

## 2. 읽는 법

### 2.1 입력 약어

| 표기 | 의미 |
| --- | --- |
| `Seg` | 3D grayscale segmentation만으로 계산 가능 |
| `Seg + 3D Color` | 3D color Doppler volume 또는 jet segmentation 필요 |
| `Seg + Doppler` | PW/CW Doppler 또는 별도 Doppler 수치 필요 |

### 2.2 공개 벤더 지원 상태

| 표기 | 의미 |
| --- | --- |
| `명시적` | 공개 자료에서 measurement 이름 또는 매우 구체적인 기능이 직접 확인됨 |
| `패키지 확인` | 해당 분석 패키지/기능 존재는 공개 자료로 확인되지만 개별 measurement 이름은 제한적으로만 확인됨 |
| `이번 조사에서 미확인` | 공개 자료에서 해당 항목 지원을 확인하지 못함 |

## 3. 핵심 결론

- **Mitral morphology** 쪽은 GE와 Philips 모두 공개 자료상 상당히 강하다.
- **Aortic morphology**는 두 회사 모두 공개 패키지는 확인되지만, 개별 measurement 목록은 MV보다 공개도가 낮다.
- **MR regurgitation 정량**은 Philips가 공개 자료상 더 적극적이다. 특히 3D Auto CFQ를 통해 MR `RVol` 정량을 직접 내세우고 있다.
- **AR regurgitation 정량**은 가이드라인상 중요하지만, 이번 조사에서 GE/Philips 공개 자료 기준으로 MR만큼 구체적인 자동화 measurement 패키지 설명은 제한적이었다.

## 4. Detailed Measure List: Mitral Valve

| Measurement | 주요 용도 | 입력 | 명확한 정의 | 왜 측정해야 하는가 | 수학적 계산 | 가이드라인 근거 | GE 공개 지원 | Philips 공개 지원 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mitral annular AP diameter | morphology, repair planning | `Seg` | 승모판륜 best-fit plane에서 anterior midpoint와 posterior midpoint 사이의 거리 | annulus의 전후 확장을 반영한다. 기능성 MR에서는 annulus가 늘어나고, 수술/시술 planning에서는 ring sizing과 판막 형태 판단에 직접 연결된다. | `D_AP = ||p_ant - p_post||` | 3D echo 권고문은 MV annulus의 `commissure-to-commissure`, annular surface area, annular height, aorto-mitral angle을 volumetric quantification 대상으로 제시한다. 수술 TEE 권고문은 leaflet heights와 annulus-coaptation 관계 측정을 강조한다. [G1], [G4] | `명시적` 4D Auto MVQ table에 `A-P diameter`가 직접 기재됨. [V1] | `명시적` Philips IFU 검색 결과에 `Annulus Area`, closure line, leaflet data가 직접 제시되고 MVNA.I/MVA가 annulus/leaflet automatic measurements를 제공한다고 설명한다. AP diameter 자체 명칭은 공개 자료에서 직접 못 봤지만 annulus measurement 패키지는 명시적이다. [V5], [V6], [V7] |
| Mitral commissural diameter | morphology, repair planning | `Seg` | anterolateral commissure와 posteromedial commissure 사이의 거리 | annulus의 횡방향 확장을 보여준다. AP diameter와 함께 annulus 비대칭성과 saddle remodeling을 이해하는 기본값이다. | `D_CC = ||p_AL - p_PM||` | 3D echo 권고문은 commissure-to-commissure diameter를 MV volumetric quantification의 대표 측정값으로 직접 제시한다. [G1] | `명시적` 4D Auto MVQ table에 `AL-PM diameter`가 직접 기재됨. [V1] | `패키지 확인` MVNA.I/MVA가 annulus와 leaflet anatomy measurement를 제공한다고는 공개돼 있으나 commissural diameter 명칭 자체는 이번 조사에서 공개 문서로 직접 확인하지 못했다. [V5], [V6], [V7] |
| Mitral annular perimeter | morphology, sizing | `Seg` | annular contour를 따라 한 바퀴 도는 곡선 길이 | annulus 둘레는 ring sizing과 serial follow-up에 유용하다. area만으로는 놓치기 쉬운 비원형 변화를 잡는 데 도움이 된다. | `P = Σ ||p(i+1)-p(i)||` | 3D echo 권고문은 annular circumference 전체를 한 시야에서 파악하는 3D의 장점을 강조한다. [G1] | `명시적` 4D Auto MVQ table에 `Annulus Perimeter`가 직접 기재됨. [V1] | `패키지 확인` annulus measurement 패키지 존재는 확인되지만 perimeter 명칭은 공개 문서에서 직접 확인하지 못했다. [V5], [V6], [V7] |
| Mitral annular area | morphology, sizing, MR mechanism | `Seg` | annular contour를 best-fit plane에 투영한 면적 또는 saddle의 3D surface area | annulus dilatation을 대표하는 값이다. functional MR, degenerative MR, pre/post intervention 비교에 핵심적이다. | 투영면적: projected polygon area. 실제면적: triangulated surface area 합 | 3D echo 권고문은 `mitral annular surface area`를 직접 측정 대상으로 제시한다. [G1] | `명시적` 4D Auto MVQ table에 `Annulus Area 3D`가 직접 기재됨. [V1] | `명시적` Philips IFU 검색 결과에 `Annulus Area (2D)`가 직접 제시된다. MVNA.I/MVA도 annulus measurements를 공식적으로 홍보한다. [V5], [V6], [V7] |
| Mitral annular height | morphology, saddle geometry | `Seg` | annular point들의 best-fit plane에 대한 signed distance range | saddle flattening은 valve competence 저하와 연관될 수 있다. annulus가 평평해질수록 leaflet coaptation mechanics가 나빠질 수 있다. | `H = max(d_i) - min(d_i)` | 3D echo 권고문은 `height of the saddle-shaped mitral valve`를 측정 가능한 항목으로 직접 언급한다. [G1] | `명시적` 4D Auto MVQ table에 `Annulus Height`가 직접 기재됨. [V1] | `패키지 확인` annulus/leaflet model은 공개되지만 annular height 명칭 자체는 이번 조사 자료에서 직접 확인하지 못했다. [V5], [V6], [V7] |
| Aorto-mitral angle | repair planning, LVOT/SAM risk | `Seg` | AV annulus plane과 MV annulus plane 사이의 각도 | 좁은 aorto-mitral angle은 SAM 및 LVOT obstruction 위험과 연결된다. 수술 전 planning에서 중요하다. | `θ = arccos(n_MV · n_AV)` | 3D echo 권고문은 aortic root와 mitral annulus 사이 angle을 MV volumetric quantification의 대표 예로 제시한다. 수술 TEE 권고문은 MV-AV plane angle이 post-repair SAM predictor라고 설명한다. [G1], [G4] | `명시적` 4D Auto MVQ table에 `Mitral-Aortic Angle`이 직접 기재됨. [V1] | `패키지 확인` MVNA.I가 annulus, leaflets, aorta 모델링을 제공한다고는 되어 있으나 angle 명칭은 이번 조사에서 직접 확인하지 못했다. [V5], [V7] |
| Leaflet area (AML/PML) | prolapse, tissue reserve, repair planning | `Seg` | anterior leaflet 및 posterior leaflet의 surface area | leaflet tissue excess/deficiency를 수치로 보여준다. degenerative disease의 prolapse, repair 가능성, leaflet remodeling을 설명하는 데 유용하다. | leaflet mesh surface area 합 | 수술 TEE 권고문은 anterior/posterior leaflet length와 leaflet-related geometry를 측정하라고 권고하고, 3D 기반 measurements가 parallax error를 줄인다고 설명한다. [G4] | `명시적` 4D Auto MVQ table에 `Anterior Leaflet Area`, `Posterior Leaflet Area`가 직접 기재됨. [V1] | `명시적` Philips IFU 검색 결과에 `Anterior Leaflet Area`, `Posterior Leaflet Area`가 직접 제시된다. [V5] |
| Leaflet length (AML/PML) | repair planning, SAM risk | `Seg` | insertion 또는 annular reference에서 free edge까지의 leaflet 길이 | leaflet length imbalance는 prolapse 평가와 repair planning에 중요하고, anterior/posterior leaflet 비는 SAM risk와 관련된다. | leaflet centerline 또는 reference curve의 geodesic length | 수술 TEE 권고문은 posterior/anterior leaflet lengths를 측정해야 하며, ratio가 SAM 예측에 중요하다고 설명한다. [G4] | `명시적` 4D Auto MVQ table에 `Anterior Leaflet Length`, `Posterior Leaflet Length`가 직접 기재됨. [V1] | `명시적` Philips IFU 검색 결과에 `Anterior Leaflet Length`, `Posterior Leaflet Length`가 직접 제시된다. [V5] |
| Coaptation length / closure line / coaptation area | valve competence, prolapse/gap evaluation | `Seg` | 수축기 leaflet 간 접촉 길이 또는 면적. Philips 자료의 closure line은 접촉선 기반 표현으로 이해할 수 있다. | coaptation이 충분해야 역류를 막을 수 있다. coaptation이 짧거나 끊기면 MR 가능성이 커지고, repair durability 평가에도 중요하다. | 길이: contact line arc length. 면적: inter-leaflet distance `< ε` 영역의 면적 | Philips의 4D MVA/MVNA.I는 closure line과 coaptation/segmentation을 명시적으로 다룬다. 수술 TEE 권고문은 annulus-to-coaptation relation, coaptation-related geometry를 강조한다. [G4], [V5], [V6] | `이번 조사에서 미확인` GE 공개 자료에서 coaptation length/area 명칭 자체는 직접 확인하지 못했다. 단 coaptation point landmark는 확인된다. [V1] | `명시적` Philips IFU 검색 결과에 `Anterior Closure Line Length`, `Posterior Closure Line Length`, `Total Open Coaptation Area (3D)`가 직접 제시된다. [V5] |
| Tenting height | secondary MR mechanism | `Seg` | mid-systole에서 annular plane과 coaptation point 사이의 수직 거리 | leaflet tethering이 심할수록 coaptation point가 심실 쪽으로 끌려 내려가며 MR 기전을 설명한다. chronicity와 significance의 surrogate marker로 쓰인다. | `H_tent = distance(coaptation point, annular plane)` | 수술 TEE 권고문은 tenting degree를 MR chronicity/significance surrogate로 설명하고, `tenting height, area, volume` 측정을 직접 언급한다. [G4] | `명시적` 4D Auto MVQ table에 `Tenting Height`가 직접 기재됨. [V1] | `명시적` Philips IFU 검색 결과에 `Tenting Volume Fraction`이 직접 제시된다. height 명칭은 직접 보지 못했지만 tenting 계열 지원은 명시적이다. [V5] |
| Tenting area / volume | secondary MR mechanism | `Seg` | annular plane과 systolic leaflet surface 사이의 enclosed area/volume | 2D 단면 하나보다 전체 tethering burden을 더 잘 보여준다. secondary MR 환자에서 geometry-driven regurgitation을 설명하기 좋다. | area: long-axis polygon area. volume: enclosed surface volume | 수술 TEE 권고문은 `tenting height, area, volume`을 3D post-processing으로 측정할 수 있다고 설명한다. [G4] | `이번 조사에서 미확인` GE 공개 자료에서 area/volume 명칭은 이번 조사에서 직접 확인하지 못했다. [V1], [V2] | `명시적` Philips IFU 검색 결과에 `Tenting Volume Fraction`이 직접 제시된다. absolute tenting volume 명칭은 이번 조사에서 직접 확인하지 못했다. [V5] |
| Anatomic mitral valve area (MVA) | MS grading | `Seg` | leaflet tip level에서 직접 planimetry한 해부학적 승모판 개구 면적 | MS에서 가장 직관적이고 중요한 지표다. rheumatic MS는 irregular/eccentric orifice가 흔해서 3D multiplanar guidance가 특히 유리하다. | valve axis 직교 다중 평면 중 최소 orifice area | ASE RHD 권고문은 severe rheumatic MS를 `MVA <= 1.5 cm²` 등으로 제시하고, 3DE가 irregular/eccentric orifice에서 더 정확하고 재현성이 높다고 설명한다. [G3] | `이번 조사에서 미확인` GE MVQ 공개 자료에서 MVA 직접 계산 명칭은 확인하지 못했다. | `패키지 확인` Philips 구조심장용 자료는 MV anatomy/closure line measurements를 제공한다고 하나, MVA라는 용어를 공개 자료에서 직접 measurement 명칭으로 확인하지는 못했다. [V6], [V7] |
| Commissural fusion extent | rheumatic morphology | `Seg` | commissural separation이 사라진 길이 또는 비율 | rheumatic MS의 핵심 morphology다. 단순히 면적만 보는 것보다 기전을 설명해 주며 PBMV suitability 판단에도 연결된다. | commissural line에서 fused segment 길이 / 전체 commissural length | ASE RHD 권고문은 rheumatic MS morphology로 leaflet thickening, commissural fusion, restricted motion 등을 강조한다. [G3] | `이번 조사에서 미확인` | `패키지 확인` Carpentier-based MV segmentation은 공개돼 있으나 commissural fusion quantification 명칭은 이번 조사에서 직접 확인하지 못했다. [V6] |
| 3D vena contracta area (MR) | MR severity refinement | `Seg + 3D Color` | MR jet neck의 가장 좁은 단면적 | MR orifice는 흔히 비원형이라 2D width 하나만으로는 과소/과대평가될 수 있다. 3D VCA는 특히 eccentric 또는 functional MR에서 더 적절하다. | jet centerline에 직교한 단면 중 최소 area | ASE 3D echo 문서는 3D-derived VCA가 2D VC diameter보다 Doppler EROA와 더 잘 상관한다고 설명한다. 2017 ASE MR guideline은 `3D VCA > 0.4 cm²`가 severe MR를 시사한 연구를 언급한다. [G1], [G2] | `이번 조사에서 미확인` GE 공개 자료에서 MR 3D color-based VCA 자동 정량 패키지는 이번 조사에서 직접 확인하지 못했다. | `부분 확인` Philips는 3D Auto CFQ로 MR regurgitant flow 정량을 공개적으로 홍보하나, VCA 명칭 자체보다 RVol 중심이다. [V8] |
| MR EROA | MR severity | `Seg + Doppler` | effective regurgitant orifice area | lesion severity 자체를 반영하는 핵심 정량값이다. chamber remodeling보다 더 직접적으로 “구멍이 얼마나 큰가”를 나타낸다. | `EROA = RVol / VTI_MR` 또는 3D VCA 근사 | ASE regurgitation guideline은 VC cross-sectional area가 EROA를 반영하는 true lesion severity parameter라고 설명하고, EROA와 RVol이 outcome predictor로 강하다고 기술한다. [G2] | `이번 조사에서 미확인` | `부분 확인` Philips MR 3D Auto CFQ 자료는 RVol을 전면에 내세우고, EROA/RVol이 강한 outcome predictor라고 설명한다. 다만 제품이 EROA를 직접 리포트하는지 이번 조사에서 공개 자료로 확증하지 못했다. [V8] |
| MR regurgitant volume / regurgitant fraction | MR severity, follow-up | `Seg + Doppler` | 한 박동당 역류량과 전체 승모판 통과량 대비 역류량 비율 | 실제 volume overload burden을 보여준다. 치료 전후 비교와 예후 평가에 직관적이다. | `RVol = EROA × VTI_MR` 또는 stroke volume difference. `RF = RVol / SV_MV` | ASE regurgitation guideline은 `RVol`이 volume overload severity를, `RF`가 환자 특이적 비율을 나타내며, `EROA`와 `RVol`이 outcome predictor로 강하다고 설명한다. severe primary MR table은 `EROA ≥0.4 cm²`, `RVol ≥60 mL`, `RF ≥50%`를 제시한다. [G2] | `이번 조사에서 미확인` | `명시적` Philips 3D Auto CFQ 공개 자료는 `RVol` 정량을 핵심 value proposition으로 직접 홍보한다. [V8] |

## 5. Detailed Measure List: Aortic Valve

| Measurement | 주요 용도 | 입력 | 명확한 정의 | 왜 측정해야 하는가 | 수학적 계산 | 가이드라인 근거 | GE 공개 지원 | Philips 공개 지원 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Aortic annulus max/min diameter | sizing, TAVR/TAVI, repair | `Seg` | systolic annulus contour의 장축/단축 직경 | aortic annulus는 흔히 타원형이다. 단일 직경만 보면 undersizing/oversizing 위험이 있어 max/min diameter를 함께 봐야 한다. | annular contour principal axis 기반 `D_max`, `D_min` | 수술 TEE 권고문은 LVOT와 aortic annulus diameter를 early-to-mid systole에 측정해야 하며, elliptical geometry일 수 있다고 설명한다. [G4] | `패키지 확인` GE 4D Auto AVQ는 aortic outflow tract를 자동 segment, align, quantify한다고 공개한다. [V3], [V4] | `패키지 확인` Philips는 3DQ Advanced with AVA와 structural heart planning용 3D measurements를 공개한다. [V7], [V9] |
| Aortic annulus perimeter / area | sizing, TAVR/TAVI | `Seg` | annulus hinge-point contour의 둘레와 면적 | device sizing에서 직경보다 더 안정적인 경우가 많다. 비원형 annulus를 더 정확히 반영한다. | contour arc length, polygon area | AS focused update는 표준 continuity equation의 한계로 circular LVOT assumption을 지적하고 3D TEE direct planimetry가 이를 피할 수 있다고 설명한다. [G5] | `패키지 확인` AVQ의 목적이 device sizing/orientation용 aortic outflow quantification임은 명시적이나 perimeter/area 개별 명칭은 공개 자료에서 직접 확인하지 못했다. [V3], [V4] | `패키지 확인` 공개 자료에서 AVA와 3D-based measurements는 확인되지만 annulus perimeter/area 명칭 자체는 이번 조사에서 직접 확인하지 못했다. [V7], [V9] |
| LVOT area | continuity equation, AS grading | `Seg` | annulus level 또는 guideline-defined level에서의 LVOT cross-sectional area | LVOT를 원형으로 가정하면 AVA가 과소평가될 수 있다. 3D planimetry는 이 오차를 줄인다. | centerline 직교 단면 area | 3D echo 권고문은 LVOT가 elliptical이며 3D planimetry가 더 정확하고 재현성이 좋다고 설명한다. AS focused update도 circular LVOT assumption이 continuity equation의 major limitation이라고 적고 3D TEE direct planimetry를 대안으로 제시한다. [G1], [G5] | `패키지 확인` `Automatically segments, aligns and quantifies the aortic outflow tract`라는 설명이 있어 LVOT 계열 geometry 지원은 강하게 시사된다. [V3], [V4] | `패키지 확인` Philips 3DQ Advanced는 3D-based LV stroke volume 및 objective AVA assessment를 위해 MPR measurements를 제공한다고 설명한다. [V7] |
| Anatomic AVA (planimetry) | AS morphology / anatomy | `Seg` | systole에서 직접 planimetry한 가장 좁은 해부학적 개구 면적 | direct anatomy를 보여준다. doming 또는 irregular opening에서 2D off-axis 오류를 줄이는 장점이 있다. | systolic en-face minimal orifice area | 3D echo 권고문은 3D TTE planimetered AVA가 feasible하며 continuity values 및 invasive AVA와 잘 상관한다고 설명한다. RHD guideline도 leaflet edges level에 맞춘 3D multiplanar guidance를 권고한다. [G1], [G3] | `패키지 확인` 4D Auto AVQ가 aortic valve quantification package인 것은 공개돼 있다. [V2], [V3], [V4] | `명시적` Philips는 `3DQ Advanced with Aortic Valve Area (AVA)`를 공개적으로 홍보한다. [V7] |
| Effective AVA by continuity equation | AS severity | `Seg + Doppler` | LVOT SV와 transaortic flow 보존으로 계산한 effective aortic valve area | flow 상태가 다를 때 gradient만으로는 stenosis severity를 오판할 수 있어 effective AVA가 중요하다. 실제 혈류 관점의 stenotic severity를 반영한다. | `AVA_eff = CSA_LVOT × VTI_LVOT / VTI_AV` | AS focused update는 continuity equation의 개념과 공식, 필요한 세 가지 측정값을 자세히 제시한다. [G5] | `이번 조사에서 미확인` AVQ와 Doppler auto-measure는 모두 있으나 공개 자료상 continuity equation AVA를 한 패키지에서 직접 산출한다고까지는 이번 조사에서 확증하지 못했다. | `패키지 확인` Philips는 3D-based LV stroke volume과 objective AVA assessment를 공개적으로 설명한다. continuity-equation AVA인지 planimetry AVA인지 공개 문구만으로는 완전히 분리되지 않는다. [V7] |
| Dimensionless index (velocity ratio / VTI ratio) | AS severity backup metric | `Doppler` | LVOT와 AV의 velocity 또는 VTI 비 | LVOT area 측정 오차를 줄이는 장점이 있어, continuity equation을 보완하는 안정적인 지표다. | `DVI = VTI_LVOT / VTI_AV` 또는 `V_LVOT / V_AV` | AS focused update는 DVI가 LVOT CSA를 continuity equation에서 제거해 error를 줄이는 방법이며, `<0.25`가 severe stenosis를 시사한다고 설명한다. [G5] | `이번 조사에서 미확인` | `이번 조사에서 미확인` |
| Cusp geometric height / free-edge length | repair planning | `Seg` | cusp insertion nadir에서 free edge까지의 길이, 또는 자유연 길이 | cusp tissue adequacy와 symmetry를 보여주며 repairability 평가에 중요하다. | leaflet surface geodesic length 또는 free-edge arc length | 수술 TEE 권고문은 `geometric height`, `length of each cusp free edge`를 preprocedure assessment 그림과 본문에서 제시한다. [G4] | `이번 조사에서 미확인` | `이번 조사에서 미확인` |
| Effective height | AV repair durability | `Seg` | annular plane에서 leaflet tip/coaptation reference까지의 수직 거리 | cusp prolapse를 잡아내고, repair 후 재발 위험 예측에 중요하다. | `eH = perpendicular distance(reference point, annular plane)` | 수술 TEE 권고문은 effective height가 `>9 mm`면 정상/준정상 AV function 가능성이 높다고 설명한다. [G4] | `이번 조사에서 미확인` | `이번 조사에서 미확인` |
| Coaptation height / coaptation length | AV competence, AR recurrence risk | `Seg` | cusp들이 이완기에서 서로 접촉하는 높이 또는 길이 | cusp가 충분히 맞물려야 AR를 막는다. repair 후 durability를 평가하는 핵심 geometry다. | 중심 long-axis에서 height 측정, 또는 contact line length 계산 | 수술 TEE 권고문은 normal coaptation height가 1-2 mm이며, post-repair coaptation height `>4 mm`가 long-term AR recurrence risk 감소와 연관된다고 설명한다. [G4] | `이번 조사에서 미확인` | `이번 조사에서 미확인` |
| Sinus of Valsalva / STJ diameter | AR mechanism, root remodeling | `Seg` | sinus level과 STJ level의 직경 또는 평균 직경 | root 또는 STJ dilatation은 cusp malcoaptation을 유발해 AR의 기전이 된다. valve만 봐서는 놓치는 root cause를 설명한다. | centerline 직교 단면에서 max/min/mean diameter 계산 | 3D echo 권고문은 aortic valve 단면 plane을 LVOT, sinus of Valsalva, STJ로 이동시켜 각 단면적을 얻을 수 있다고 설명한다. [G1] | `패키지 확인` AVQ의 범위가 aortic outflow tract/device sizing인 만큼 관련 geometry 지원 가능성은 높으나 sinus/STJ 개별 measurement 명칭은 공개 자료로 직접 확인하지 못했다. [V3], [V4] | `패키지 확인` Philips는 MVNA.I에서 aorta modeling, 3DQ Advanced에서 structural heart measurements를 설명하지만 sinus/STJ 개별 명칭은 이번 조사에서 직접 확인하지 못했다. [V7], [V9] |
| 3D vena contracta area (AR) | AR severity refinement | `Seg + 3D Color` | AR jet neck의 가장 좁은 단면적 | AR jet도 eccentric/noncircular할 수 있어 2D VC width 단독 사용의 한계를 보완한다. | jet centerline 직교 최소 area | ASE RHD guideline은 moderate/severe rheumatic AR에서 `3DE with color Doppler`로 VC area 평가를 고려하라고 권고한다. ASE 2017 regurgitation guideline은 AR에서 여러 parameter 통합이 필요함을 강조한다. [G2], [G3] | `이번 조사에서 미확인` | `이번 조사에서 미확인` |
| AR EROA | AR severity | `Seg + Doppler` | effective regurgitant orifice area | lesion severity를 직접 반영한다. LV dilation이 시작되기 전에도 regurgitation burden을 정량화할 수 있다. | `EROA = RVol / VTI_AR` | ASE regurgitation guideline은 AR quantitative grading에 `EROA`, `RVol`, `RF`를 포함한다. severe AR table에는 `EROA ≥0.3 cm²`가 제시된다. [G2] | `이번 조사에서 미확인` | `이번 조사에서 미확인` |
| AR regurgitant volume / regurgitant fraction | AR severity, timing of intervention | `Seg + Doppler` | 한 박동당 역류량과 전체 박출량 대비 비율 | 실제 LV volume overload burden을 보여준다. chronic AR 추적관찰과 수술 시점 논의에서 유용하다. | `RVol = EROA × VTI_AR` 또는 stroke-volume difference. `RF = RVol / total SV` | ASE regurgitation guideline은 severe AR에 `RVol ≥60 mL`, `RF ≥50%`, `EROA ≥0.3 cm²`를 제시하며, AR는 여러 parameter 통합 해석이 필요하다고 강조한다. [G2] | `이번 조사에서 미확인` | `이번 조사에서 미확인` |

## 6. 실제 제품 관점에서 추천하는 측정 세트

### 6.1 1차 출시 후보: morphology-first

가이드라인과 벤더 공개 근거를 함께 봤을 때, 엔진 1차 버전에서 가장 설득력 있는 세트는 아래와 같다.

- MV: annular AP diameter
- MV: commissural diameter
- MV: annular perimeter
- MV: annular area
- MV: annular height
- MV: aorto-mitral angle
- MV: AML/PML area
- MV: AML/PML length
- MV: coaptation/closure-line 계열
- MV: tenting height
- MV: anatomic MVA
- MV: commissural fusion extent
- AV: annulus max/min diameter
- AV: annulus area/perimeter
- AV: LVOT area
- AV: anatomic AVA
- AV: cusp geometric height / free-edge length
- AV: effective height
- AV: coaptation height
- AV: sinus/STJ diameter

이 세트는 다음 장점이 있다.

- 3D grayscale segmentation만으로 상당 부분 구현 가능하다.
- 가이드라인 문맥이 분명하다.
- GE/Philips 공개 자료와도 제품 메시지가 잘 맞는다.

### 6.2 2차 출시 후보: hemodynamic fusion

- MR 3D VCA
- MR EROA
- MR RVol / RF
- Effective AVA by continuity equation
- DVI
- AR 3D VCA
- AR EROA
- AR RVol / RF

이 세트는 임상적 가치는 크지만 아래 이유로 2차 출시가 더 안전하다.

- 3D grayscale만으로는 부족하다.
- color Doppler와 spectral Doppler 품질 관리가 필요하다.
- 가이드라인상 단일 수치 진단을 피해야 하므로 interpretation layer까지 함께 설계해야 한다.

## 7. GE / Philips 공개 자료 기반 Vendor Matrix

### 7.1 Mitral valve

| 기능 묶음 | GE HealthCare | Philips | 비고 |
| --- | --- | --- | --- |
| MV annulus geometry | `명시적` `A-P diameter`, `AL-PM diameter`, `Annulus Perimeter`, `Annulus Area 3D`, `Annulus Height` 공개 [V1] | `명시적` annulus measurements, `Annulus Area`, dynamic mitral analysis 공개 [V5], [V6], [V7] | 두 회사 모두 공개 자료상 강함 |
| MV leaflet geometry | `명시적` anterior/posterior leaflet area, length, posterior leaflet angle 공개 [V1] | `명시적` anterior/posterior leaflet area, length, angle 공개 [V5] | 두 회사 모두 strong |
| MV coaptation / closure line | `부분 확인` coaptation point landmark는 확인되지만 direct coaptation metrics는 이번 조사에서 제한적 [V1] | `명시적` closure line lengths, coaptation area 공개 [V5], [V6] | Philips가 공개 자료상 더 구체적 |
| MV tenting | `명시적` tenting height 공개 [V1] | `명시적` tenting volume fraction 공개 [V5] | 둘 다 지원 정황 있음 |
| MV prolapse-related metrics | `부분 확인` billowing height는 predecessor에 없었다는 언급만 확인 [V1] | `명시적` maximum prolapse height 공개 [V5] | 공개도는 Philips가 더 높음 |
| MR volume quantification | `이번 조사에서 미확인` | `명시적` 3D Auto CFQ로 MR RVol 정량 홍보 [V8] | Philips가 공개 메시지 명확 |

### 7.2 Aortic valve

| 기능 묶음 | GE HealthCare | Philips | 비고 |
| --- | --- | --- | --- |
| Aortic valve quantification package | `명시적` 4D Auto AVQ 존재 확인 [V2], [V3], [V4] | `명시적` 3DQ Advanced with AVA 존재 확인 [V7] | 둘 다 공개 패키지 존재 |
| Aortic outflow tract geometry | `명시적` aortic outflow tract auto segment/align/quantify 공개 [V3], [V4] | `패키지 확인` 3D MPR / structural heart measurements 공개 [V7], [V9] | GE 쪽 공개 문구가 더 직접적 |
| Aortic valve area | `패키지 확인` AVQ는 valve quantification용이지만 AVA 명칭 자체는 이번 조사에서 공개 문서로 직접 확인하지 못함 | `명시적` AVA를 제품명 수준으로 공개 [V7] | Philips 쪽이 더 직접적 |
| AV repair geometry: effective height, coaptation height, geometric height | `이번 조사에서 미확인` | `이번 조사에서 미확인` | 가이드라인상 중요하지만 공개 제품 브로셔에서는 잘 드러나지 않음 |

## 8. 제품 메시지로 옮기면 좋은 표현

아래 문구는 가이드라인과 벤더 동향을 동시에 반영한 엔진 positioning에 적합하다.

- "3D TEE segmentation 기반으로 annulus, leaflet, coaptation, tenting, valve area를 정량화"
- "형태학적 판막 정량과 Doppler 기반 혈역학 정량을 분리하여 제공"
- "MS/AS의 해부학적 개구 면적과 MR/AR의 역류 burden을 표준화된 방식으로 산출"
- "Repair 및 structural intervention planning에 필요한 annular, leaflet, aorto-mitral/aortic root geometry 제공"
- "Regurgitation severity는 단일 수치가 아닌 multiparametric framework에서 해석"

## 9. 이번 조사에서의 주의점

- 공개 자료 기준으로는 **벤더 패키지 존재**는 잘 확인되지만, **모든 개별 measurement 이름**이 다 공개되어 있지는 않다.
- 특히 AV repair 계열 geometry는 ASE 문서에는 중요하게 나오지만, GE/Philips 공개 브로셔에서는 MV처럼 세부 항목까지 잘 드러나지 않았다.
- Philips의 경우 2025 Ultrasound Workspace 7.0 IFU 검색 결과 snippet에서 현재 3D Auto MV output 목록이 매우 구체적으로 노출되었지만, 본 도구에서는 원문 PDF를 안정적으로 열지 못했다. 따라서 문서에서는 이를 "공개 IFU 검색 결과 기준"으로 취급했다.

## 10. Source Key

### Guidelines

- [G1] EAE/ASE Recommendations for Image Acquisition and Display Using Three-Dimensional Echocardiography  
  https://www.escardio.org/static-file/Escardio/Subspecialty/EACVI/education/echo-box/valvular/EAE-ASE-recommendation-image-acquisition-3D-echo.pdf?mts=1592534509000.pdf
- [G2] ASE Recommendations for Noninvasive Evaluation of Native Valvular Regurgitation (2017)  
  https://www.asecho.org/wp-content/uploads/2017/04/2017VavularRegurgitationGuideline.pdf
- [G3] ASE Recommendations for the Use of Echocardiography in the Evaluation of Rheumatic Heart Disease (2023)  
  https://www.asecho.org/wp-content/uploads/2023/01/PIIS0894731722005211.pdf
- [G4] ASE Guidelines for the Use of TEE to Assist with Surgical Decision-Making in the Operating Room (2020)  
  https://www.asecho.org/wp-content/uploads/2023/03/PIIS0894731720301334.pdf
- [G5] EACVI/ASE Focused Update on Aortic Valve Stenosis (2017)  
  https://www.asecho.org/wp-content/uploads/2025/04/2017ValveStenosisGuideline.pdf

### Vendor public materials

- [V1] GE HealthCare, 4D Auto MVQ white paper  
  https://www.gehealthcare.com/-/jssmedia/c7b01e1710ac43268cfb3c63d42b4db6.pdf
- [V2] GE HealthCare, Vivid Clinical Applications brochure  
  https://www.gehealthcare.com/-/jssmedia/gehc/us/files/products/ultrasound/vivid/redesign/resources/new-pdfs/vivid-clinical-apps-brochurejb20937xxpdf.pdf?rev=-1
- [V3] GE HealthCare Service Shop, 4D Auto AVQ product page  
  https://services.gehealthcare.com/gehcstorefront/p/SW1459AVQ
- [V4] GE HealthCare Vivid application summary snippets for 4D Auto AVQ / MVQ  
  https://www.gehealthcare.com/products/ultrasound/vivid/e-series/resources
- [V5] Philips public IFU search result for Ultrasound Workspace 7.0 / 3D Auto MV / 3D Auto CFQ  
  https://www.documents.philips.com/assets/Instruction%20for%20Use/20250711/6a9a5116ff3b4720a20ab317007a24db.pdf?feed=ifu_docs_feed
- [V6] Philips “What’s new for cardiovascular” brochure with 4D Mitral Valve Assessment  
  https://www.documents.philips.com/doclib/enc/19128829/July_2019_CE_Website_Refresh_Files_CV_What_s_New_for_Cardiovascular_%28Release_5.0%29.pdf
- [V7] Philips QLAB 10 brochure  
  https://www.documents.philips.com/doclib/enc/fetch/2000/4504/577242/577260/593280/593786/452296296041_QLAB_10.0_Brochure_CV_LR.pdf
- [V8] Philips 3D Auto Color Flow Quantification white paper / landing page  
  https://www.usa.philips.com/healthcare/white-paper/dynamic-quantification-of-mitral-regurgitation
- [V9] Philips EPIQ CVxi brochure  
  https://www.usa.philips.com/c-dam/b2bhc/master/image-guided-therapy/structural-heart-disease/epiq-cvxi-brochure.pdf
