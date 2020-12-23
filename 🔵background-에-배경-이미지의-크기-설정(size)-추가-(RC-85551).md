
- 기능설명

    CSS 표준 스펙 중 background size 기능을 추가하여 배경 @이미지의 크기를 설정

    다양한 스크린 환경에서 배경이미지를 배율로 늘리는 기능이 없어 스크린별 이미지 적용에 어려움이 있었음

    고품질의 이미지로 배경이미지를 작성하면 다양한 스크린에 적용시 이미지 품질이 떨어지는 것을 최소화 할수 있음

    기존에 스트레치 기능인 -nexa-edge fixedwidth, fixedheight = 0 사용시 이미지 배율을 조정할수 없어 이미지가 깨지는 것처럼 보이거나 이미지 품질이 떨어져 보일수 있음

    -nexa-edge fixedwidth, fixedheight = 0 사용시와 비교 필요 

- 상세기능
    - 문법

    background ::= [<bg-image> | <linear-gradient>] [<background-origin> [<background-clip>]] [<background-color>]								
    <bg-image> ::= 'none' | <imageurl> [<repeat-style>] [<position>**[ / <size> ]**]

    **<size> ::= [ <length-percentage> | auto ]{1, 2} | 'cover' | 'contain'**  

    **<length-percentage> 는 px' | '%' 가 지원 가능함**

    ```css
    background : url("./images/smiley.gif") no-repeat center center/contain border-box padding-box #ffff00;
    background : url("./images/smiley.gif") no-repeat center center/cover border-box padding-box #ffff00;
    background : url("./images/smiley.gif") no-repeat center center/100%  border-box padding-box #ffff00;
    background : url("./images/smiley.gif") no-repeat center center/100% 100% border-box padding-box #ffff00;
    background : url("./images/smiley.gif") no-repeat center center/auto border-box padding-box #ffff00;
    background : url("./images/smiley.gif") no-repeat center center/100% auto border-box padding-box #ffff00;
    background : url("./images/smiley.gif") no-repeat center center/auto auto border-box padding-box #ffff00;
    ```

    ![%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled.png](%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled.png)

    - 설명

    원본이미지 ([https://www.w3schools.com/cssref/mountain.jpg](https://www.w3schools.com/cssref/mountain.jpg)) 

    노션에 이미지를 캡처하다 보니 실제 이미지 사이즈 보다 작게 보임(1500*300)

    ![%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%201.png](%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%201.png)

    auto : 배경 이미지의 원래 크기와 비율로 표시 

    ![%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%202.png](%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%202.png)

    cover : 배경 이미지를 늘리거나 잘라내어 전체 엘리먼트를 덮도록 크기 조정

    ![%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%203.png](%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%203.png)

    contain : 배경 이미지가 전부 보이도록 크기를 조정

    ![%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%204.png](%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%204.png)

    length : 배경 이미지의 width와 height를 설정. 첫번째 값이 width, 두번째 값이 height 이며 두번째 값 미 설정시 'auto'로 처리 (원본 비율)			
    percentage : 배경 이미지의 width와 height값을 부모 엘리먼트의 비율로 설정. 첫번째 값이 width, 두번째 값이 height이며 두번째 값 미 설정시 'auto'로 처리 (원본 비율)

    ![%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%205.png](%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%205.png)

    ![%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%206.png](%F0%9F%94%B5background%20%E1%84%8B%E1%85%A6%20%E1%84%87%E1%85%A2%E1%84%80%E1%85%A7%E1%86%BC%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B4%20%E1%84%8F%E1%85%B3%E1%84%80%E1%85%B5%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC(size)%20%E1%84%8E%E1%85%AE%2009398f91205c432bac9125f0b09e79c8/Untitled%206.png)

    - 주의사항

        배경이미지 표현과 관련된 background-origin, background-clip 가 선 적용된 후에 이미지 사이즈가 처리됨

- 제약

    IE8 지원 안함(브라우저 지원 스펙에 따름)

    linear-gradient 에 [<repeat-style>] [<position>[ / <size> ]] 관련 속성이 적용이 안됨

    CSS 표준 스펙에서는 linear-gradient 는 bg-image 와 동일하게 처리됨

    추후 지원 예정임

- 참고

       [https://www.w3.org/TR/css-backgrounds-3/#the-background](https://www.w3.org/TR/css-backgrounds-3/#the-background)

- 댓글

    [https://apption.co/embeds/rcl754](https://apption.co/embeds/rcl754)