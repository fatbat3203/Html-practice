#1. welcome page
    nav 탭:
<a id="link-ch1" onclick="loadChapter('ch/ch1.html', 'link-ch1')">1. HTML5 문서 기본 작성</a>
    
    본문 탭:
<div class="chapter-card" onclick="loadChapter('ch/ch1.html', 'link-ch1')">
    <h4>ch1</h4>
    <p>HTML5 문서 기본 작성</p>

#2. chapter page
    실제 내용 탭:
<details> <summary>1. HTML5 파일의 기본 구조</summary>
    <div class="note-content">
        <p>여기에 공부한 이론 내용을 정직하게 타이핑하세요. 중요한 단어는 <code>code 태그</code>로 감싸면 강조됩니다.</p>

        <div class="info-box">
            <strong>📌 반드시 기억할 포인트:</strong><br>
            여기에 잊어버리면 안 되는 핵심 팁이나 주의사항을 정리해 두세요.
        </div>
    </div>
</details>
(단, details 뒤에 open 붙이면 페이지에 들어갈때 열려있음)

note-content 내부에서 <pre>사용시 코드 그대로 보임

#3. 저장
git add .
git commit -m "."
git push

#4. 외부 파일 사용
이미지나 오디오 동영상 같은거 -> public/source폴더에 전부 담을 예정
태그에서 실제로 사용시 그냥 "/source/~~.jpg"의 형태로 작성하면 됨
