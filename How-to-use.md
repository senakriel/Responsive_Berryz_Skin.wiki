#스킨 사용법

![](https://github.com/senakriel/Responsive_Berryz_Skin/blob/master/_skin/images/howToUse/%EC%82%AC%EC%9A%A9%EB%B2%950.png?raw=true)

&nbsp;&nbsp;\- 1. Github 메뉴의 `Clone or download` -> `Download ZIP`을 클릭하거나, [`Releases`](https://github.com/senakriel/Responsive_Berryz_Skin/releases) 된 스킨파일을 선택하여 파일을 저장합니다.<br /><br /><br /><br />

![](https://github.com/senakriel/Responsive_Berryz_Skin/blob/master/_skin/images/howToUse/%EC%82%AC%EC%9A%A9%EB%B2%951.png?raw=true)

&nbsp;&nbsp;\- 2. 다운로드 된 압축파일의 내용을 `.\WebShare0.952Rev1187\Skin\Responsive_Berryz_Skin`과 같은 방식으로 디렉토리에 복사합니다.<br /><br /><br /><br />

![](https://github.com/senakriel/Responsive_Berryz_Skin/blob/master/_skin/images/howToUse/%EC%82%AC%EC%9A%A9%EB%B2%952.png?raw=true)

&nbsp;&nbsp;\- 3. 베리즈 웹쉐어를 실행하여 `환경설정` -> `스킨` 탭에서 방금 추가한 `Responsive_Berryz_Skin` 항목을 선택하고 확인을 클릭합니다.<br /><br /><br /><br />

![](https://github.com/senakriel/Responsive_Berryz_Skin/blob/master/_skin/images/howToUse/%EC%82%AC%EC%9A%A9%EB%B2%953.png?raw=true)

&nbsp;&nbsp;\- 4. 베리즈 웹쉐어의 최상단 루트에 `.\_skin` 폴더를 공유합니다.<br /><br /><br /><br />

![](https://github.com/senakriel/Responsive_Berryz_Skin/blob/master/_skin/images/howToUse/%EC%82%AC%EC%9A%A9%EB%B2%954.png?raw=true)

&nbsp;&nbsp;\- 5. 메모장 등의 텍스트 에디터를 사용하여 `AdminKey.js` 파일을 사용자 설정에 맞게 수정합니다.<br /><br /><br /><br />

![](https://github.com/senakriel/Responsive_Berryz_Skin/blob/master/_skin/images/howToUse/%EC%82%AC%EC%9A%A9%EB%B2%955.png?raw=true)


(공유할 폴더 앞에 해당 접두어(hideKey, ex: `!공유폴더`)를 붙이면 홈페이지 옵션에서 adminKey를 입력한 사람에게만 폴더가 보이게 됩니다.)<br /><br /><br /><br />

![](https://github.com/senakriel/Responsive_Berryz_Skin/blob/master/_skin/images/howToUse/%EC%82%AC%EC%9A%A9%EB%B2%956.png?raw=true)

&nbsp;&nbsp;\- 6. `.\_skin\js` 폴더 안의 `userdata.js`를 메모장 등의 텍스터 에디터를 사용하여 사용자 설정에 맞게 수정합니다.<br /><br /><br /><br />

![](https://github.com/senakriel/Responsive_Berryz_Skin/blob/master/_skin/images/howToUse/%EC%82%AC%EC%9A%A9%EB%B2%957.png?raw=true)

&nbsp;&nbsp;\- 7. `.\_skin\images` 폴더 안의 이미지(`favicon.ico`, `logo1.png`, `logo2.png`, `profile.png`, `profileBg.jpg`)를 원하는 이미지로 변경합니다.  
(`favicon.ico`을 적용하고 싶으신 분은 6번 항목의 `custumFavicon`을 `on`으로 세팅해 주시면 됩니다.)<br /><br /><br /><br />

##추가 옵션
* 동영상 플레이어로 `JW Player 6`을 사용하고 있습니다. 해당 제품의 라이선스 키를 보유하신 분은 `.\_skin\html\mp4Player.html`파일을 에디터로 열어 `jwplayer.key = "";` 부분에 키를 입력하면 더 많은 기능을 활성화 시킬 수 있습니다.
* 동영상 플레이어에서 자막을 지원하고 싶은 경우 해당 `.mp4` 파일과 동일한 위치에 동일명의 `.srt` 파일을 세팅하면 됩니다.
* `.\_skin\lyrics` 폴더에 `.mp3`파일과 동일한 이름의 `.lrc`파일을 배치하면 `mp3Player`에서 해당 노래를 재생할 때 해당 가사를 출력할 수 있습니다. (홈페이지 세팅에서 가사지원 활성화 체크 시)  
`GetLyrics2` 프로그램을 사용하면 해당 `.mp3`파일의 `.lrc`파일을 손쉽게 다운로드 할 수 있습니다.
* `mp3Player` 에서 `Album Cover`를 사용하고 싶은 경우, `.mp3` 파일이 있는 해당 폴더 내에 이미지를 위치시키면 됩니다. 이미지가 없는 경우 3개의 이미지 중 랜덤한 하나의 이미지로 출력되며, 폴더 내에 여러개의 이미지가 있는 경우 첫번째 이미지를 커버로 사용합니다.