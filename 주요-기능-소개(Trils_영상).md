## 📌 Trils (영상 스트리밍 서비스)
> 여행 영상 공유 서비스로 스트리밍 서비스를 제공 합니다.  

## 🔵 개요
1. **간단 설명** : Video Streaming 서비스로 사용자가 더 빠르게 더 경제적으로 Video를 볼 수 있도록 함
2. **Video Converter, Probe** : ffmpeg, ffprobe

## 🔵 구체 기술 소개
### ◼︎ Video 저장/인코딩/조회 구조
![trilsInfraDiagram](https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/trilsInfraDiagram.png)
### 문제 인식과 해결책
1. **저장+인코딩 과정의 시간(약 50초)을 사용자가 소화하기엔 시간이 너무 길다.**
    - 저장, 인코딩 과정 단계 분리 및 인코딩 단계 비동기화를 통해 사용자 업로딩 체감시간 단축(약 10초 이내)
2. **인코딩을 본 서버에서만 하면 부하가 집중될 수 있다.**
    - 인코딩 전용 서버를 구축하여 부하를 분산 [[인코딩 전용 서버 repository]](https://github.com/beadoer1/triportVideo)
3. **브라우저 별로 재생 불가한 영상 코덱(H.265)이 존재한다.**
    - 원본 재생 불가 영상의 경우 우선순위를 두어 먼저 인코딩 진행하도록 설계
    - Queue를 두 개로 나누어 우선순위를 부여함

```java
// 1순위 Queue 'imposPlayQueue'
private static Queue<VideoUrlDto> imposPlayQueue = new LinkedList<>();
// 2순위 Queue 'posPlayQueue'
private static Queue<VideoUrlDto> posPlayQueue = new LinkedList<>();

@Async // 비동기 처리)
public void encodeVideo(VideoUrlDto videoUrlDto) throws IOException {
    if(!imposPlayQueue.isEmpty() || !posPlayQueue.isEmpty()){
        addQueue(videoUrlDto);
        return;
    }
    addQueue(videoUrlDto);

    while(imposPlayQueue.size() > 0 || posPlayQueue.size() > 0) {
        if(imposPlayQueue.size() > 0){
            encoding(imposPlayQueue);
        } else{
            encoding(posPlayQueue);
        }
    }
}
```

### ※ 인코딩 설정 선택 기준
![avcStandard](https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/avcStandard.png)

### ◼︎ 화질 오버스펙 다운그레이드
### 문제 인식과 해결책
1. **원본 화질이 필요보다 큰 이유로 네트워크 사용량이 많아짐**
    - 사용자 설문을 통해 의견 접수한 결과 네트워크 사용량이 너무 큼에 따라 장기간 사용이 어려울 거 같다는 의견이 있었음(아래는 사용자 의견)
        - 정말 잠깐(5분 내외) 사용했는데 네트워크 사용량이 400mb가 넘었어요. 썸네일 방식에서 클릭하면 영상을 다운로드 받는다던가, 영상 사이즈 조절이 필요할 것 같아요 ㅠㅠ
        - 용량이 큰 동영상 로드하느라 스크롤시 영상 로딩때문에 컨텐츠가 오랜시간 비어있는 경우가 있고, 네트워크 사용량도 많습니다.
        - 이미지 용량이 너무 커서 썸네일을 활용하고 클릭시 고화질의 사진을 보여주는 방식의 구현이 있으면 좋을 것 같습니다. Sns처럼 장시간 사용하기에는 wifi가 없는 환경에서 사용하기 부담스러울 것 같아요.
    - **서비스 내에서의 고화질 기준을 정하고 이에 따라 MaxBitrate를 설정 파일 크기를 줄임**  
### ※ Video 화질 선택 기준
![videoBitrate](https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/videoBitrate.png)


### ◼︎ 화질 오버스펙 다운그레이드 및 스트리밍 서비스 구현에 따른 초기 로딩 리소스 개선결과
![streamingImprovement](https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/steamingImprovement.png)

### 참고 자료
- [네이버 D2 'HTTP Live Streaming'](https://d2.naver.com/helloworld/7122) : HLS에 대한 개념 파악
- [ffmpeg-cli-wrapper github](https://github.com/bramp/ffmpeg-cli-wrapper) : java 를 통한 ffmpeg 접근을 위해 참고
- [developer-guide_examples-s3-objects](https://docs.aws.amazon.com/ko_kr/sdk-for-java/v1/developer-guide/examples-s3-objects.html) : S3 객체 접근법 활용
- [Amazon S3 TransferManager](https://docs.aws.amazon.com/ko_kr/sdk-for-java/v1/developer-guide/examples-s3-transfermanager.html)
 : S3 저장 폴더 접근법 활용
- [spring guide(Consuming a RESTful Web Service)](https://spring.io/guides/gs/consuming-rest/) : 본 서버 - 인코딩 서버 간 API 요청법 참고
- [[도서] 그림으로 공부하는 IT 인프라 구조 - 야마자키 야스시 외 3인](http://www.kyobobook.co.kr/product/detailViewKor.laf?mallGb=KOR&ejkGb=KOR&barcode=9791185890265#:~:text=%5B%EA%B7%B8%EB%A6%BC%EC%9C%BC%EB%A1%9C%20%EA%B3%B5%EB%B6%80%ED%95%98%EB%8A%94%20IT,%EA%B4%80%ED%95%B4%20%EC%84%A4%EB%AA%85%ED%95%98%EB%8A%94%20%EC%B1%85%EC%9D%B4%EB%8B%A4.) : 인프라 구조 수립에 힌트를 얻음 (CDN(p.60),Queue 우선순위(p.95),동기/비동기(p.84))





