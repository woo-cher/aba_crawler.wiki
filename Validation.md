# 게시글 유효성 검사

### :one: 연락처 유무 검사

- 정규식 패턴을 지정하고 해당 패턴의 텍스트가 없으면 연락처가 없는 것으로 간주

```
@Service
@Qualifier("customValidator")
public class CustomValidator implements ValidationStrategy {

    public static final String PHONE_REGEX =
            "(0일|영1|01|영일|공일|공1)(0|영|공)(\\.|-| )?[0-9|영|공|일|이|둘|삼|셋|사|넷|오|육|칠|팔|구]{4}(\\.|-| )?[0-9|영|공|일|이|둘|삼|셋|사|넷|오|육|칠|팔|구]{4}";

    @Override
    public boolean isExistPhoneNumber(Elements elements) {
        String str = elements.text().replaceAll(" ", "");

        Pattern pattern = Pattern.compile(PHONE_REGEX);
        Matcher matcher = pattern.matcher(str);

        if(matcher.find()) {
            return true;
        }

        return false;
    }

}
```

### :two: 유효하지 않는 키워드 여부 검사

- `enum` 형태로, Invalid 키워드를 나열하고 해당 키워드가 발견되면 긁지 않도록 함


```
public enum InvalidKeyWord implements TypeMapper {
    KEY2("머무를"),
    KEY3("머물"),
    KEY4("머무를"),
    KEY5("구합니다"),
    KEY6("찾아요"),
    KEY7("구해요"),
    KEY8("공인중개사"),
    KEY9("소장"),
    KEY10("접수"),
    KEY11("부촌"),
    KEY12("프리마켓"),
    KEY13("구함"),
    KEY14("중개업체"),
    KEY15("있을까요"),
    KEY16("재테크"),
    KEY17("투자"),
    KEY18("공지");

    ...
}

Class ~~ {
    ...

    @Override
    public boolean isInvalidPost(Elements elements) {
        parameterHandler(elements);

        for (InvalidKeyWord keyWord : InvalidKeyWord.values()) {
            if (elements.text().contains(keyWord.getName())) {
                return true;
            }
        }

        return false;
    }
}
```