## 공통
return문 사용하기 전, 개행을 한칸 넣는다.
코드에 return밖에 없는 경우는 개행을 넣지 않는다.
```
public ResponseEntity<?> get(){
  foo();

  return ResponseEntity.ok();
}

public ResponseEntity<?> get(){
  return ResponseEntity.ok();
}
```

## Controller
Parameter로 들어온 Request의 이름은 request로 명명한다.
```
public ResponseEntity<?> createCompany(@RequestBody CompanyCreateRequest request) { }
```

Dto의 데이터는 Service 계층으로 풀어서 내린다.
```
companyService.createCompany(
  request.email(),
  request.password(),
  request.name()
);
```

## Service
repository에서 데이터를 가져오는 코드가 중복된다면, 함수화 하여 재사용성을 높인다.
```
private Company findCompany(Long companyId) {
  return companyRepository.findById(companyId)
                          .orElseThrow(() -> new CharleeException(CommonErrorCode.NOT_FOUND));
}
```


## Entity

생성자 위치는 필드 선언부 바로 아래 둔다.  
팩터리 메서드는 생성자 아래에 둔다.
```
public class Company extends Common {

    private Long id;
    private String name;
    private Account account;

    private Company(String name, Account account) {
        this.name = name;
        this.account = account;
    }

    public static Company createEntity(String email, String password, String name) {
        Account account = Account.createEntity(email, password, Role.COMPANY);

        return new Company(name, account);
    }

    public void updateEntity(String email, String password, String name) {
        this.account.updateEntity(email, password);
        this.name = name;
    }
}

```

## DTO
dto/request  
dto/response  
폴더에 각각 ClassNameRequest, ClassNameResponse 이름으로 명명한다.

