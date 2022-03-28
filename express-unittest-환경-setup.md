```
npm i

npm start
```

# test 환경 설정

## 테스트 툴 설정

- Jest: https://jestjs.io/
- node-mocks-http: https://www.npmjs.com/package/node-mocks-http

```
npm i -D jest node-mocks-http
```

## jest 에 맞는 ES6 의 import 가 아닌, commonJS 설정 (바벨 사용)

- commonjs 형식이 아닌, ES6 의 import,export 구문 사용  
  그래서 package.json 에서 type 을 module 로 사용  
  jest 는 es6의 모듈에서 잘 동작하지 않음.  
  그래서 테스트할 때는 ES6 => commonJS 로 변환하는 작업 필요  
  그 작업이 `@babel/plugin-transform-modules-commonjs` 이 해줌
- 설정 후 최신문법인 ES6 로 import 하면 test 에서 자동으로 commonjs 로 변환해서 jest 가 정상 동작하도록 함!

```sh
npm i --save-dev @babel/plugin-transform-modules-commonjs
```

```sh
# .babelrc
{
     "env": {
          "test": {
               ## 테스트 환경에서 사용할거야
               ## plugins 를 modules 를 commonjs 로 한다는 의미
               "plugins": [
                    "@babel/plugin-transform-modules-commonjs"
               ]
          }
     }
}
```

```sh
jest --init
```

```sh
## package.json 수정
jest --watchAll
```

- `--watchAll` 은 jest 동작 시 모든 것을 테스트 하도록 함!(변경 후 저장하면 테스트 수행)

```sh
npm run test
```

## test 용 환경 변수 설정

- `.env`

  ```sh
  JWT_SECRET=secret
  JWT_EXPIRES_SEC=86400
  BCRYPT_SALT_ROUNDS=12
  DB_HOST=localhost
  DB_USER=root
  DB_DATABASE=dwitter
  DB_PASSWORD=dwitter1234!
  CORS_ALLOW_ORIGIN=localhost
  CSRF_SECRET_KEY=sdfsdf
  ```

- `jest.config.mjs`

  ```mjs
  // The paths to modules that run some code to configure or set up the testing environment before each test
  setupFiles: ['dotenv/config'],
  ```

  - 테스트 실행 시 setupFiles 에 정의된 것을 먼저 수행, 즉 먼저 수행할 파일 등록\
    jest 를 동작하기 이전에 dotenv 를 실행해주라는 의미  
    => 테스트를 실행할 때 프로젝트에 필요한 모든 환경 변수 실행 가능  
    단, .env 는 product 정보니깐 test 정보인 .env 를 바라보게 해야함
    test 스크립트 수정 `DOTENV_CONFIG_PATH=./.env.test jest --watchAll`
    window 의 경우 cross-env 패키지 설치 후 `cross-env DOTENV_CONFIG_PATH=./.env.test jest --watchAll` 로 수정

```sh
  npm i -D cross-env
```

```sh
# package.json
test: cross-env DOTENV_CONFIG_PATH=./.env.test jest --watchAll
```

- `cross-env` window 에서 env 파일 바라보게 하기 위해
- `DOTENV_CONFIG_PATH=./.env.test` 테스트 시, env 파일을 `.env.test` 파일을 보게 하기 위한 설정

## 임의의 (테스트용) 랜덤 데이터를 생성하기 위해 faker 설치

````sh
npm i -D @faker-js/faker
```

## jest 자동 완성을 위한 jest type 설치

```sh
npm i -D @types/jest
````

- jest 의 자동 완성 기능을 사용하기 위해

## 테스트 커버리지에 대하여

```sh
jest --coverage
```

- jest 커버리지 확인 하는 방법

````sh
# package.json
"coverage": "jest --coverage"
```
```sh
# npm run coverage
```
- 스크립트 추가 및 수행

```js
// jest.config.mjs
// collectCoverageFrom: undefined, =>
collectCoverageFrom: ['**/*.{js,jsx}', '!**/node_modules/**'],,

```
- `collectCoverageFrom: undefined` => `collectCoverageFrom: ['**/*.{js,jsx}', '!**/node_modules/**'],`
- `collectCoverageFrom: undefined` 값으로 설정 된 경우 테스트 코드를 작성한 거에 한 해서만 보여줌
- `collectCoverageFrom: ['**/*.{js,jsx}', '!**/node_modules/**'],` 으로 변경할 경우 전체 코드에 대해서 coverage 를 보여줌
=> `collectCoverageFrom` 어떤 파일을 대상으로 coverage 를 조사할 것인지 정의하는 공간
- `'**/*.{js,jsx}'` 모든 경로 파일 중에서 `js`, `jsx` 인 경우 커버리지에 포함
  `'!**/node_modules/**'` node_modules 의 모든 파일을 커버리지에서 제외 한다
---

# 모킹하는 방법!?

- `auth.test.js`

```js
import jwt from 'jsonwebtoken';
import * as userRepository from '../../data/auth.js';

// jsonwebtoken mock, 정의한 것도 mock(userRepository)
jest.mock('jsonwebtoken');
jest.mock('../../data/auth.js');
````

- 기존에 있는 기능들을 전반적으로 모킹?!?
- package 뿐만 아니라 내가 정의한 것도 mocking 가능

```js
it('Authorization header 가 없는 경우, 401 반환', async () => {
  const request = httpMocks.createRequest({
    method: 'GET',
    url: '/tweets',
  });
  const response = httpMocks.createResponse();
  const next = jest.fn();

  await isAuth(request, response, next);

  expect(response.statusCode).toBe(401);
  expect(response._getJSONData().message).toBe('Authentication Error');
  expect(next).not.toBeCalled();
});
```

- next 와 같이 함수 같은 것도 `jest.fn()` 형태로 모킹 가능

```js
it('JWT 의 user id 와 일치하지 않으면, 401 반환', async () => {
  const token = faker.random.alphaNumeric(128);
  const userId = faker.random.alphaNumeric(32);
  const request = httpMocks.createRequest({
    method: 'GET',
    url: '/tweets',
    header: { Authorization: `Bearer ${token}` },
  });
  const response = httpMocks.createResponse();
  const next = jest.fn();
  // verify 가 함수니깐, mock(jest.fn) 할 때 콜백 함수를 등록해서 verify() 처럼 모킹할 수 있음
  // 약간 패턴을 verify(token, secret, callback) 이니깐, mocking 부분도 함수로 jest.fn((token, secret, callback) => {})
  // 으로 형태를 유사하게! 하기!!
  // 여기서는 무조건 error 만들기 위해 callback 함수를 error 호출하게 모킹함
  jwt.verify = jest.fn((token, secret, callback) => {
    callback(undefined, { id: userId });
  });
  userRepository.findById = jest.fn((id) => Promise.resolve(undefined));

  await isAuth(request, response, next);

  expect(response.statusCode).toBe(401);
  expect(response._getJSONData().message).toBe('Authentication Error');
  expect(next).not.toBeCalled();
});
```

- 위에서 jwt 기능을 제공하는 `jsonwebtoken` 자체를 모킹했고,  
  실제 mocking 된 것을 사용하기 위해 `jwt.verify = jest.fn((token, secret, callback) => { ...}) ` 패턴으로 `jwt.verify` 함수를 mocking 함  
  이때 실제 동작하는 `jwt.verify` 의 형태에 맞게 `jest.fn((token, secret, callback) => { ...})` 을 정의하는 형태로 모킹함! => 실제 함수 형태로 모킹
- `userRepository.findById = jest.fn((id) => Promise.resolve(undefined));` 도 마찬가지로 verify 가 통과되면 로직적으로 `userRepository.findById` 로 실제 값을 조회한다. 이때 실제 로직을 수행하는 것이 아닌, 우리가 생각하는 테스트를 맞춰서 mocking 했다. (여기서는 jwt 를 받았는데 원하는 유저가 없는 경우니깐 id 받으면 undefined 반환하도록 구성)