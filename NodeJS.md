## Node.js
Node.js는 확장성 있는 네트워크 애플리케이션(특히 서버 사이드) 개발에 사용되는 소프트웨어 플랫폼이다. 작성 언어로 자바스크립트를 활용하며 Non-blocking I/O와 단일 스레드 이벤트 루프를 통한 높은 처리 성능을 가지고 있다. <br/>

내장 HTTP 서버 라이브러리를 포함하고 있어 웹 서버에서 아파치 등의 별도의 소프트웨어 없이 동작하는 것이 가능하며 이를 통해 웹 서버의 동작에 있어 더 많은 통제를 가능케 한다.


## npm 명령어
npm install <module> : 이 모듈을 부품으로 사용 <br/>
npm install <module> -g : 이 모듈을 독립적으로 사용 <br/>
npm install <module> --save : 이 프로젝트의 의존성을 명시하여 이 프로젝트의 패키지를 쉽게 가져올 수 있다. <br/>
npm init -> npm상에서 현재의 디렉토리를 패키지로 지정, 초기화 (다른 사람도 npm으로 이것을 쉽게 다운받을 수 있다) <br/>

## 기본 문법
app.get('/', function(req, res) { <br/>
res.send('Hello'); <br/>
}); <br/>

## callback function
callback function : 사용자에 의해 호출되는 것이 아닌 특정 함수에서 호출돼 필요시 코드 내에서 사용되는 함수 <br/>
 -> 일회성 함수의 경우 콜백 함수를 익명함수로 지정하여 사용 시 코드를 간결하게 할 수 있음 <br/>

## 순서
동기 실행은 순서대로 실행, 비동기 실행은 중간에 비동기함수가 있으면 그 다음것이 먼저 실행될 수 있다. <br/>

javascript, npm, router(중개자) <= node.js, module, controller(연결을 도와줌) <br/>

## 정적, 동적 서비스
app.use(express.static('public')) <br/>
: public 폴더 안의 정적인 파일을 이용할 수 있다. <br/>

html에는 이미 화면에 표시된 코드를 동적으로 바꿀 수 있는 능력이 없다. <br/>

차이 <br/>
정적인 파일의 경우에는 요청이 들어올 때 마다 새로고침만 하면 적용된다. <br/>
동적인 파일은 노드application을 다시 껐다 켜야 적용된다. <br/>

## Template Engine
< >, </ > 안써도 된다.  <br/>

설치 (이전 버전은 jade) <br/>
npm install pug --save <br/>

app.set('view engine', 'pug'); <br/>
app.set('views', './views'); <br/>
app.get('/template', function(req, res) { <br/>
  res.render('temp', {time: Date()}); <br/>
}); <br/>
template으로 들어오면 temp라는 파일을 pug문법으로 해석한 후에 사용자에게 response 해준다. <br/>
render안서 객체를 만들어 변수를 전달해 줄 수 있다. <br/>

tab : pug는 안에 있다는걸 표현하기 위해 tab 표시 해줘야한다~ <br/>
줄바꿈 : 새로운 태그가 된다. <br/>
- : 자바스크립트 사용 <br/>

## Query String
: <url>?<변수> <br/>
req.query.<변수> 으로 접근 <br/>
res.send(req.query.<변수> + req.query.<변수>); 이렇게 추가 가능 <br/>

## Semantic URL
: query string 없애고 / 추가된다 <br/>
app.get('/topic/:<변수>/:<변수>', function(req, res) <br/>
req.params.<변수> 으로 접근 <br/>

## Post
default는 get -> url 방식으로 전달 --- app.get() <br/>

post -> body객체 -> property만들고 값을 넣음 -> 사용자에게 전달 --- app.post() <br/>


body-parser : post방식으로 전송된 데이터를 애플리케이션에서 사용할 수 있록록 하는 확장기능 모듈 <br/>
-> expressjs.com 에 검색 <br/>
ex ) var title = req.body.title; <br/>
이런 방식으로 사용 가능 <br/>

## Watcher - Superviser
npm install supervisor -g <br/>
: -g (전역) <br/>

## 파일 쓰기
var fs = require('fs'); // 파일 시스템 모듈 가져오기 <br/>
app.post('/topic', function(req, res){ <br/>
  var title = req.body.title; <br/>
  var description = req.body.description; <br/>
  fs.writeFile('data/' + title, description, function(err) { <br/>
    if(err) { <br/>
      console.log(err); // 상세한 에러를 사용자에게 알려주면 위험하다(해킹에 위험). <br/>
      res.status(500).send('Internal Server Error'); // 오류를 기계들에게 알려줌 <br/>
    } <br/>
    res.send('Success!!'); <br/>
  }); <br/>
}); <br/>

## 피일 읽기
app.get(['/topic', '/topic/:id'], function(req, res){ // 배열로 url 담음 <br/>
  fs.readdir('data', function(err, files){ // /files : data 안의 파일들이 배열로 담김 <br/>
    if(err) { <br/>
      console.log(err); <br/>
      res.status(500).send('Internal Server Error'); <br/>
    } <br/>
    var id = req.params.id; <br/>
    // id 값이 있을 때 <br/>
    if(id) { <br/>
      fs.readFile('data/' + id, 'utf8', function(err, data) { <br/>
        if(err){ <br/>
          console.log(err); <br/>
          res.status(500).send('Internal Serval Error'); <br/>
        } <br/>
        res.render('view', {topics: files, title: id, description: data}); <br/>
      }); <br/>
    } <br/>
    // id 값이 없을 때 <br/>
    else { <br/>
      res.render('view', {topics: files, title: 'Welcome', description: 'Hello, JavaScript for server.'}); // 주입하고자 하는 내용을 객체에 전달 <br/>
    } <br/>
  }); <br/>
}); <br/>

## 파일 업로드
multer 모듈 사용 <br/>
var multer = require('multer'); <br/>
var _storage = multer.diskStorage({ <br/>
  destination: function (req, file, cb) { <br/>
    cb(null, 'uploads/') // callback 함수 <br/>
  }, <br/>
  filename: function (req, file, cb) { <br/>
    cb(null, file.originalname) <br/>
  } <br/>
}) <br/>
// var upload = multer({ dest: 'uploads/' }); // uploads/ : 저장될 장소 <br/>
var upload = multer({ storage: _storage }); // storage : 사용자가 지정한 이름 사용 <br/>

app.post('/upload', upload.single('userfile'),function(req, res){ //single('userfile') : req 객체 안에 file property(사용자가 전송한 파일 정보)를 넣어준다. <br/>
  res.send('Uploaded : '  + req.file.filename); <br/>
}) <br/>

app.use('/user', express.static('uploads')); // 업로드 파일에 접근(정적이므로 이것을 사용) <br/>

## OrientDB
var OrientDB = require('orientjs'); // orientjs 모듈 등록 <br/>
var server = OrientDB({ <br/>
  host: 'localhost', <br/>
  port: 2424, <br/>
  username: 'root', <br/>
  password: '1234' <br/>
}); <br/>
var db = server.use('o22'); // db사용 <br/>

pug 에서는 <br/>
1. | : 특정 헤더 주지 않고 글을 쓸 수 있다. <br/>
2. if문이 가능하다. <br/>
3. \- : 이것의 뒤는 javascript 언어로 처리된다. <br/>
 -> encodeURIComponent(topic['@rid']) <br/>
    escape : url 에서 특수문자를 사용하면 안되므로 다른 문자로 바꿔준다. <br/>

