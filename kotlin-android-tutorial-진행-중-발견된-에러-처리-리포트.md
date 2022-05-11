# Bootstrap method returned null
## 문제
- fragment layout 의 view 를 binding 한 뒤, 버튼을 통해 다른 fragment 로 action 처리 중 발생
- 관련 코드
```kt
val binding = DataBindingUtil.inflate<FragmentTitleBinding>(inflater,
            R.layout.fragment_title,container,false)

binding.playButton.setOnClickListener { view : View ->
            view.findNavController().navigate(R.id.action_titleFragment_to_gameFragment)
}
```
위 코드 중 setOnClickListener 과정에서 에러가 발생하였다.
## 해결
- java 버전이 tutorial 과정 글과 달라서 발생한 문제였다.
- build.gradle 에서 이 부분에 대한 코드 추가
```
compileOptions {
    sourceCompatibility = 1.8
    targetCompatibility = 1.8
}
```
## 참고링크
https://stackoverflow.com/questions/54224065/bootstrap-method-returned-null-android-crash-immediately-on-launch

***

