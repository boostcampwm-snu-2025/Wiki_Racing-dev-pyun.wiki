# Welcome to the Wiki_Racing-dev-pyun wiki!

해당 Wiki는 어떻게 이번 개인프로젝트 주제인 `WikiRacing`을 구현할 것인지 그 방식을 담은 위키입니다.

## 위키레이싱이란?
<img width="560" height="360" alt="image" src="https://github.com/user-attachments/assets/dab80f53-ca74-4b4c-bd04-c24ecbb58b78" />

위키 안에 있는 링크만을 이용해서 특정 문서로부터 다른 문서까지 가는 것을 목표로 하는 게임을 의미합니다.  
여기에서 금지되는 사항은 다음과 같습니다:  
- 외부 검색창 또는 검색 엔진을 이용하여 다른 문서로 이동하는 것  
- URL을 조작하여 이동하는 것  
- 위키 내부의 검색창을 이용하는 것  
- 기타 위키문서 내부의 링크를 이용하지 않은 경우를 모두 포함.
- **이전 창으로 돌아가는 것**

자세한 사항은 아래 Wiki 문서를 참고하시면 더욱 이해가 쉬울 것입니다.

[위키레이싱(나무위키)](https://namu.wiki/w/%EC%9C%84%ED%82%A4%EB%A0%88%EC%9D%B4%EC%8B%B1)  
[Wikiracing](https://en.wikipedia.org/wiki/Wikiracing)

## 구현
### 디자인
- `TailWindCSS`를 이용해, 깔끔한 디자인을 추구
- `SkeletonUI` 등 다양한 React 디자인을 활용해 디자인적으로 깔끔하고 사용자가 이용하기 편한 페이지를 만들고 싶음.

-디자인 예시-
(TODO: 그림 그려서 추가)


### 구현 기능
- 난이도 판단 기능 (Word2Vec을 이용한 난이도 판단)
- 리더보드 (`난이도 x 위키 문서까지 가는데 얼마나 걸렸는지 시간 or 찾은 문서 수`)
- 역링크 허용여부 (아이템으로 구현? 혹은 난이도 차감 요인으로 구현?)
- 기타 구현 (TODO: 한번 찾아봅시다.)

### AI 사용은 얼마나?
- 기본적인 코딩이 가능한 부분은 직접
- React에서 이해를 하지 못한 부분은 AI가 작성하고 admit하는 방식으로 작성