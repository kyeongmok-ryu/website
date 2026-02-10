1. Introduction

본 연구는 RF impedance matching 문제를 LLM 기반으로 해결할 수 있는지 평가하는 것을 목표로 한다. 동일한 데이터셋에 대해 Vanilla LLM과 Tool-augmented Agent를 비교하였다.

2. Problem Setup

<img width="237" height="176" alt="image" src="https://github.com/user-attachments/assets/d5dd8183-7f1b-4c9f-a4b7-45b2f30091df" />

Matching topology: Shunt capacitor + Series inductor

Objective:

<img width="224" height="66" alt="image" src="https://github.com/user-attachments/assets/79f39038-2561-462e-910c-e96ced7621db" />

3. Vanilla LLM Approach

LLM에게 수식 유도 및 계산을 직접 수행하도록 요청하였다.
그러나 다음 문제가 발생하였다:

Angular frequency 계산 오류

부정확한 impedance transformation 식

논리적 모순 발생

수치 검증 부재

이 결과는 LLM이 물리 기반 수식을 안정적으로 생성하지 못함을 보여준다.

4. Tool-Augmented Agent

Agent 구조는 다음과 같다:

LLM → Tool 호출

Python → deterministic numerical optimization 수행

Optimization Strategy

a. Global Search

result_global = differential_evolution(
    objective,
    bounds,
    strategy='best1bin',
    popsize=15,
    tol=1e-6
)


b. Local Refinement

result_local = minimize(
    objective,
    result_global.x,
    bounds=bounds,
    method='L-BFGS-B'
)


이 방식은 local minimum을 방지하면서 높은 정밀도로 수렴한다.

5. Results

Agent 결과:

<img width="303" height="171" alt="image" src="https://github.com/user-attachments/assets/af3d384e-5d26-45f2-a7e5-891c41b8e711" />

수치적으로 완전한 매칭이 달성되었다.

6. Discussion

Vanilla LLM은 symbolic reasoning 기반이며, 수치적 검증이 없다.
Agent 구조는 deterministic tool을 사용하여 재현 가능하고 물리적으로 일관된 결과를 제공한다.

7. Conclusion

LLM 단독 사용은 RF 수학적 설계에 부적합하다.
Tool-augmented 구조가 실제 공학 응용에 적합하다.
