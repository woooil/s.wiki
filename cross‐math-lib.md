## Todo

* CreateBoard
- [ ] 결과가 소수점인 경우 방지
  - 지금처럼 operand를 먼저 결정하는 것이 아니라 operator를 먼저 결정한 후, $A \div B$가 있다면 $A$를 non-prime 중에서 결정하고 (재미를 위해서. 번거로우면 prime을 포함해도 무관) 나서 $B$를 $A$의 약수로 결정하는 것도 좋을 것 같음
- [ ] 결과가 음수인 경우 방지
  - 문제: *, / 먼저 계산해서 피감수 >= 감수가 되도록 할 수 있긴 하겠지만 곱셈이 껴있을 경우 수가 빠르게 커져서 범위 안에 있는 수를 못 찾을 확률이 너무 너무 큼 !!
- [ ] fixedBoard 반영
  - [x] 개발의 편의를 위해서 `fixedBoard`에 result는 포함하지 않는 것으로 (연산 결과를 지정할 수는 없는 것으로) 조건을 설정해도 좋을 것 같음 (결정은 개발자의 몫!!!)
  - [ ] Operator를 먼저 결정하는 방식으로 바꾼다면, operator 결정 시 나눗셈은 fixedBoard가 지정한 (potential) dividend가 prime이 아닐 경우에만 가능하게 제한하면 좋을 것 같음 (operand 결정에는 크게 어려움이 없을 거라 예상)
- [x] 연산 순서 지키기 (*, / -> +, -)
- [x] 정렬 (odd line - even line 대응되도록)
  - `Board`에서, `data` property에 raw하게 저장할 것이 아니라, `Board: { operands: [][], operators: [][], results: [][] }` 이런 식으로 semantic하게 저장하면 `Board`를 생성하기도 쉽고 UI로 가공하기에도 훨씬 쉬울 것 같음.
  - 개인적으로는 이게 가장 중요하다고 생각 ...
  - Current (example):
```
6 / 1 - 9 = -3 
 +   /   +   
 6 / 2 - 2 = 1 
 +   -   -   
 8 / 3 * 3 = 8 
 =   =   =   
 20   -2.5   8
```