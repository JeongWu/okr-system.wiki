## @AllArgsConstructor vs @RequiredArgsConstructor
### @RequiredArgsConstructor 
- 초기화 되지 않은 final 필드와 @NonNull 어노테이션이 붙은 필드에 대한 생성자 생성
### @AllArgsConstructor
-  모든 필드에 대한 생성자 생성

## @Autowired vs final
- @Autowired: 필드 주입(Field Injection)
- final: 생성자 주입(Constructor Injection)
  - 순환 참조 방지
  - 테스트 용이
  - 의존성이 명시적-> 품질 좋은 코드 
  - immutable ->오류 방지
  
