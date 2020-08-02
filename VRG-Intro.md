# Video Resource Generator

이 문서에서는 Video Resource Generator 서비스의 구성 요소인 Video Resource Generator (이하 VRG) 서비스를 다룹니다.

## 수행하는 기능
HTTP 요청을 통하여 비디오 파일을 전달받으면, 이를 기반으로 썸네일 스프라이트와 미리보기 클립 등을 생성하여 반환합니다.

서비스는 순수하게 전달받은 비디오 파일을 기반으로 자원을 생성하는 작업만을 담당하며, 서비스 내에 파일을 저장 및 보존하지 않는 Stateless함을 유지합니다.

## 파일 제공시 유의사항
이 서비스에서 주로 다루는 비디오, 이미지 등의 파일은 텍스트 데이터와 달리 Binary 형식을 가집니다. 파일을 전송하는 측에서는 수신측 런타임이 바이너리 파일을 다루는 방식에 따라 파일을 전송해주어야 합니다.

예를 들어 Node.js 서비스에서 파일을 전송하는 경우, 수신측 Node.js는 바이너리 파일에 대하여 비동기 I/O를 수행하기 위하여 읽기 스트림 형태로 받을 수 있어야 하며, 이는 전송측에서 처리해주어야 합니다. 아래는 `form-data`와 `got`을 사용하여 파일을 전송하는 예제입니다.

```ts
import fs from 'fs';
import FormData from 'form-data';
import got from 'got';

const formData = new FormData();
// 수신측에서 바이너리 파일임을 식별할 수 있는 Key 이름 설정; 'file'
formData.append('file', fs.createReadStream('./test.mp4'));
// 텍스트 데이터도 함께 전송 가능
formData.append('name', 'unnamed');
formData.append('ext', 'png');

try {
  const { body } = await got.post('http://localhost:3000/sprite', {
    body: formData
  })

  // 이후 전송받은 영상 관련 자원을 활용한 후속 작업 진행
  res.status(200);
  res.json(JSON.parse(body));
} catch (e) {
  console.error(e);
}
```

`axios` 또는 다른 HTTP 통신 관련 모듈을 사용해도 무방하나 사소한 버그들이 존재하여 `got`으로 대체합니다.

## `multer`
VRG 서비스에서는 파일을 수신하고 로컬 스토리지에 저장하기 위하여 `multer` 모듈을 사용합니다. `multer`는 Node.js Express 개발자들이 만든 `multipart/form-data`를 파싱 모듈입니다. 요청 본문을 통하여 텍스트 이외의 바이너리 데이터를 전송하는 경우, `multer` 등의 파싱 모듈을 사용하지 않는다면 Node.js 런타임 상에서 해당 데이터를 다룰 수 없습니다.

`multer`는 미들웨어 형식으로 사용하며, 이는 `src/middlewares/multer.ts`에서 확인할 수 있습니다.

### `multer` 관련 모듈의 테스트
`multer`에 대한 단위 테스트 진행을 위하여 별도 미들웨어 모듈로 분리하여 작성하였습니다. 이때 `multer`가 저장할 파일을 Express의 `request` 상에 전달해야 `multer`가 작업을 수행할텐데, 이 `request` 객체에 바이너리 파일을 전달할 방법을 아직 파악하지 못하여 관련 테스트는 작성을 보류한 상황입니다.

Stack Overflow 및 `multer` 공식 Repository에 질문을 올렸고, 이후에도 지속적으로 적절한 테스트 방법을 강구할 계획입니다.

## API Specification

### 썸네일 스프라이트 생성
비디오 파일을 요청으로 전달받으면, 해당 파일을 기반으로 썸네일 스프라이트를 생성한다. 이 썸네일 스프라이트는 영상 시청시 재생 컨트롤 바의 구간 탐색 아이콘에 마우스를 가져갔을 때, 해당 시점에 어떤 영상 내용이 시작되는지를 정지 화면 형태의 이미지로 미리보기할 수 있는 기능을 구현하는 데에 사용된다.

썸네일 스프라이트는 `sprite-{videoId}`라는 식별값을 가지며, 이를 파일명으로 가진다.

- **URL**: `/vrg/sprite`
- **Method**: `POST`
- **Request Format**:
    |No.|필드 이름|필드 데이터형식|설명|
    |----|--------|------------|----|
    |1|`file`|`binary`|비디오 파일 데이터(`.mp4`)|
    |2|`videoId`|`string`|비디오 파일의 식별값(`uuid`)|
    |3|`videoSize`|`number`|비디오 파일의 크기로, Byte 단위|
    |4|`videoInterval`|`number`|썸네일 스프라이트의 촬영 시간 간격으로, Second 단위|
- **Request Sample**:
    ```js
    // 비디오 파일 데이터는 `multipart/form-data` 형식으로 첨부된다
    {
      videoId: 'ad6732b2176s87a1bd1219ce',
      videoSize: 1270493,
      videoInterval: 5
    }
    ```
- **Response Format**:
    |No.|필드 이름|필드 데이터형식|설명|
    |----|--------|------------|----|
    |1|`file`|`binary`|썸네일 스프라이트 파일(`.jpg`)|
    |2|`spriteId`|`string`|썸네일 스프라이트의 식별값(`sprite-uuid`)|
    |3|`spriteSize`|`number`|썸네일 스프라이트의 크기로, Byte 단위|
    |4|`videoInterval`|`number`|썸네일 스프라이트의 촬영 시간 간격으로, Second 단위|
- **Response Sample**:
    ```js
    // 썸네일 스프라이트 데이터는 `multipart-form-data` 형식으로 첨부된다
    {
      spriteId: 'sprite-ad6732b2176s87a1bd1219ce',
      spriteSIze: 54832,
      videoInterval: 5
    }
    ```

### 미리보기 클립 생성
비디오 파일을 요청으로 전달받으면, 해당 파일을 기반으로 미리보기 클립을 생성한다. 이 미리보기 클립은 영상 목록 상의 개별 항목에 마우스를 가져가면, 해당 영상의 일부 내용을 확인할 수 있는 무음 영상이 자동 재생되는 기능을 구현하는 데에 사용된다.

미리보기 클립은 `thumbnail-{videoId}`라는 식별값을 가지며, 이를 파일명으로 가진다.

- **URL**: `/vrg/preview`
- **Method**: `POST`
- **Request Format**:
    |No.|필드 이름|필드 데이터형식|설명|
    |----|--------|------------|----|
    |1|`file`|`binary`|비디오 파일 데이터(`.mp4`)|
    |2|`videoId`|`string`|미리보기 클립의 식별값(`uuid`)(`uuid`)|
    |3|`videoSize`|`number`|비디오 파일의 크기로, Byte 단위|
    |4|`previewStartTime`|`string`|비디오 파일 상에서 미리보기 클립이 시작하는 시간(`HH:MM:SS`)|
    |5|`previewEndTime`|`string`|비디오 파일 상에서 미리보기 클립이 끝나는 시간(`HH:MM:SS`)|
- **Request Sample**:
    ```js
    // 비디오 파일 데이터는 `multipart/form-data` 형식으로 첨부된다
    {
      videoId: 'ad6732b2176s87a1bd1219ce',
      videoSize: 1270493,
      previewStartTime: '00:00:05',
      previewEndTime: '00:00:35'
    }
    ```
- **Response Format**:
    |No.|필드 이름|필드 데이터형식|설명|
    |----|--------|------------|----|
    |1|`file`|`binary`|미리보기 클립 파일(`.mp4`)|
    |2|`previewId`|`string`|미리보기 클립의 식별값(`preview-{uuid}`)|
    |3|`previewSize`|`number`|썸네일 스프라이트의 크기로, Byte 단위|
- **Response Sample**:
    ```js
    // 미리보기 클립 데이터는 `multipart-form-data` 형식으로 첨부된다
    {
      previewId: 'preview-ad6732b2176s87a1bd1219ce',
      previewSIze: 123932,
    }
    ```
