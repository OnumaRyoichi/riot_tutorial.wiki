### UI/UX改善の際に導入するフレームワークについて

#### 背景

* Viewの部分をサーバーサイドから独立させたい
* サーバーサイドのロジックはできるだけ変更したくない
* 作成したUIを使い回せるようにしたい  

以上のことから、今回はJavaScriptのViewに特化したフレームワークを採用したいと考え、

1. React.js
2. Vue.js
3. Riot.js

の３つのフレームワークについて調査をしました。  
その結果、「Riot.js + jquery」で実装したいと考えたため、導入のメリットデメリットをまとめます。

##### Riot.jsとは？
React.jsを意識してView部分に特化して作られた超軽量フレームワーク。
JSXというJavaScript(JSX)の中に、HTMLを書く独自のプリコンパイルの仕組みを取り入れているReact.jsに対してHTMLの中にJavascriptやCSSを書く仕組みを取り入れている。

    <todo>
      <h3>{ opts.heading }</h3>
      <ul>
        <li each={ items }>{ title }</li>
      </ul>
      <form onsubmit={ add }>
        <input>
          <button>Add #{ items.length + 1 }</button>
        </input>
      </form>
      this.items = []
      add(e) {
        var input = e.target[0]
        this.items.push({ title: input.value })
        input.value = ''
      }
    </todo>

##### Riot.js　vs Vue.js and React.js
[What are the best JavaScript libraries for building a UI ?](http://www.slant.co/topics/3286/compare/~react_vs_vue-js_vs_riot)
こちらのサイトを参考にしてRiot.jsを導入した際、他の二つのフレームワークと比較した時に、メリットとなる点を挙げます

###### 軽量  
react.min.js 約43kb  
vue.min.js   約25kb  
riot.min.js  約9kb  
比較するとこの通り、格段に軽いです。用件を詰め切れておらず相違があったら申し訳有りませんが、reactをもし採用するにしてもreactのすべての機能が必要ではないと思います。また今ままでjQueryのみを使ってできていたものにいきなりReactなど大きなフレームワークを入れるのは大げさかつ多大な学習コストが必要と考えました。

###### シンプルな分、簡単に実装できる  

react.js

```    
class Todo extends React.Component {
  constructor(props) {
    super(props);
    this.state = {items: [], text: ''};
  }

  render() {
    const {items, text} = this.state;
    return (
      <div>
        <h3>TODO</h3>
        <ul>
          <li>{items.map((item, i)=> <li key={i}>{item}</li>)}</li>
        </ul>
        <form onSubmit={this._onSubmit}>
          <input onChange={this._onChange} value={text}/>
          <button>Add #{items.length + 1}</button>
        </form>
      </div>
    );
  }

  _onChange(e) {
    this.setState({text: e.target.value});
  }

  _onSubmit(e) {
    e.preventDefault();
    const {items, text} = this.state;
    this.setState({
      items: items.concat(text),
      text: ''
    });
  }
}

ReactDOM.render(<Todo/>, mountNode);
```

riot.js

```
<todo>
  <h3>TODO</h3>

  <ul>
    <li each={ item, i in items }>{ item }</li>
  </ul>

  <form onsubmit={ handleSubmit }>
    <input>
    <button>Add #{ items.length + 1 }</button>
  </form>

  this.items = []

  handleSubmit(e) {
    var input = e.target[0]
    this.items.push(input.value)
    input.value = ''
  }
</todo>
```


Riotでは、HTMLとJavaScriptはより見慣れた形であらわれます。どちらも、同じコンポーネントのもとにありますが、きちんとそれぞれが分けられています。HTMLはJavaScriptのテンプレート変数(expressions)と混ぜることができます。

再利用可能なコンポーネントとして分離しつつも、レイアウトとロジックを分けるのに一番すっきりした文法を取れる。

###### 実装例
今回は、HA内のadminaccsのログイン画面をサンプルに当てます。

loginForm.html
```
<!-- １つのview(html)で使用するタグをここで読み込む -->
<script src='/HA/view/adminAccs/component/loginForm.tag' type="riot/tag"></script>
<script src='/HA/view/adminAccs/component/inputTextField.tag' type="riot/tag"></script>

<!-- 共通のレイアウトブロック内に表示する要素のタグを記述 -->
<div class="container">
  <loginForm></loginForm><!-- 今回のカスタムタグを設置 -->
</div>
<script>
  <!-- riot.mountでレンダリングする。またphpからの値を受け取る必要がある場合はここで受けとり、<loginForm></loginForm>のプロパティとして渡す。 -->
  riot.mount('loginForm', {
    showAttentionText: '<?php _ECHO(com_isEmptyString($_g_controller->message)) ?>'
  });
</script>
```

loginForm.tag  
※スタイルに関するclassは省略
```
<loginForm>
　　<div class="">
　　　　<div class="">
　　　　　　<p class="">Accs Admin</p>
　　　　　　</div>
　　　　　<form id="input_form" class="">
　　　　　　　　<inputTextField props={ inputOpts.id } />
　　　　　　　　<inputTextField props={ inputOpts.password } />
　　　　　　　　<div if={ !opts.showAttentionText }>
　　　　　　　　　　<p class="jsc_loginAttentionText loginAttentionText">メールアドレスおよびパスワードを<br>再度ご確認ください。</p>
　　　　　　　　</div>
　　　　　　</form>
　　　　　　<div class="mdl-card__actions mdl-card--border">
　　　　　　　　<rippleButton props={ buttonOpts.login } />
　　　　　　</div>
　　　　</div>
　　　　<script>
　　　　　　this.inputOpts = {
　　　　　　　　id: { id: 'txtAdminLoginId', type: 'text', text: 'LOGIN ID' },
　　　　　　　　password: { id: 'txtAdminPassword', type: 'password', text: 'PASSWORD' },
　　　　　　}
　　　　　　this.buttonOpts = {
　　　　　　　　login: {
　　　　　　　　　　text: 'LOGIN',
　　　　　　　　　　onClickEvent: function() {
　　　　　　　　　　　　controller_submit('adminaccs', 'login');
　　　　　　　　　　}
　　　　　　　　}
　　　　　　}
　　　　　　this.on('mount', function() {
　　　　　　　　// 外部のJavaScriptファイルのメソッドを呼び出す場合に記述
　　　　　　　　new adminAccs();
　　　　　　})
　　</script>
</loginForm>
```

inputTextField.tag
```
<inputTextField>
  <div class="">
    <input class="" type={ opts.props.type } id={ opts.props.id } name={ opts.props.id }>
    <label class="" for={ opts.props.id }>{ opts.props.text }</label>
  </div>
</inputTextField>
```

rippleButton.tag
```
<rippleButton class="rippleButton">
  <button class="ripple general_floatRight" type="submit" onMousedown={ rippleEffect } onClick={ opts.props.onClickEvent }>
    <span class="ripple__efect"></span>
    { opts.props.text }
  </button>
  <style>
    .ripple {
      margin: 20px;
      background-color: #f7f7f7;
      height: 100px;
      width: 200px;
      text-align: center;
      line-height: 100px;
      cursor: pointer;
      overflow: hidden;
      position: relative;
    }
    .ripple__efect {
      width: 150px;
      height: 150px;
      position: absolute;
      border-radius: 100%;
      pointer-events: none;
      transform: scale(0);
      opacity: 0;
      background: #999999;
    }
    .ripple__efect.is-show {
      animation: ripple 0.5s ease-out;
    }
    @keyframes ripple {
      from {
        opacity: 1;
      }
      to {
        transform: scale(2);
        opacity: 0;
      }
    }
  </style>
  <script>
    rippleEffect(e) {
      var _self = e.target;
      var x = e.offsetX;
      var y = e.offsetY;

      var $effect = $(e.target).find('.ripple__efect');
      var w = $effect.width();
      var h = $effect.height();

      $effect.css({
        left: x - w / 2,
        top: y - h / 2
      });

      if(!$effect.hasClass('is-show')) {
        $effect.addClass('is-show');

        setTimeout(function() {
          $effect.removeClass('is-show');
        }, 500);
      }
    }
  </script>
</rippleButton>
```

adminaccs.js
```
// ここではインスタンスごとの引数のやり取りをしてinitializeメソッドに渡す処理のみを記載
function AdminAccsLogin() {
  this.initialize();
}
//複数のインスタンスを生成した際に必要最小限しか呼び出されないようにメソッドはprototype内に記述
AdminAccsLogin.prototype = {
  initialize: function() {
　　　　　　　　//初期処理を記述
    this.bindEvent()
  },
  //イベントハンドラに対するコールバックのみを記述
  bindEvent: function() {
    $('#txtAdminLoginId').click(function() {
      console.log('test')
    })
    $('#testLoginButton').click(function() {
      controller_submit('adminaccs', 'login')
    })
  }
}
```

実装にかなり自由度があるため、フロントの処理の流れを明確にしておくことで、チーム内の誰が作っても品質を担保できるように、また複数人で一つの機能を実装する際に制約を保つことで効率良く開発できるようにする。
また、html、cssのコーディング規約を別途作成し、html,cssの品質を担保します。

###### jQueryとの共存  
どのフレームワークもviewの部分に特化しているためアニメーションに弱いが、おそらく今後jqueryがまだ必要な部分が出てくると思われます。
その際reactとjqueryはお互いDOMを触りに行くため必要に応じて複雑な制御が必要になる可能性がある。
現在はデザインが不確定な状態でもし後々どんどん複雑なアニメーションが追加されていった場合reactとjqueryのプラグインも上記の理由から相性が悪いです。
一方riot.jsは「どのブラウザやどんな環境でも動くように」と作られているためjqueryとの共存も可能です。また、今jqueryをバッサリ切るということは既存の処理は大抵jqueryが使われているため、工数が格段に跳ね上がり得策ではないと思われます。

[http://recruit.gmo.jp/engineer/jisedai/blog/react-with-jquery/](http://recruit.gmo.jp/engineer/jisedai/blog/react-with-jquery/)

その点riot.jsは「jqueryの必要を減らす」という考え方なため、極力使わない考えだが(必要以上、使用しないコードは入れたくない)万が一必要になった際に共存できる。

###### まとめ  
最終的には上記の実装例で実装していき、その後既存のJavaScriptを含め、riot.jsのイベントハンドラの考えで順次実装していき(現状助長なコードやロジックが含まれていると考えている)たいです。

```
<login>
  <form onsubmit={ submit }

  </form>

  // this method is called when above from is submitted
  submit(e) {

  }
</login>
```

また、松田さんが理想とおっしゃっていた「phpからはjsonのみを返すように」というのは今後サーバーサイドのロジックが変わっていくにつれて実装していくことになると思います。  
その際にはreact.jsを使って中のロジックをまた合わせて変えていくのがいいと思いました。