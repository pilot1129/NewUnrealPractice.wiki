Blueprintable
=============
UCLASS Macro에 Blueprintable 태그가 있는 모든 C++ class는 UE4 editor에서 블루프린트화가 가능   
블루프린트를 사용하면 GUI에서 C++ Class의 속성을 customize 가능

BluprintType
=============
이 키워드를 사용한 UCLASS를 다른 블루프린트에서 변수로 사용 가능   
블루프린트의 왼쪽 패널의 변수 그룹에서 블루프린트 변수 생성 가능   
불가능하게 하고 싶으면 NotBlueprintType 지정


UE_LOG
=============
`UE_LOG(LogTemp, Warning, TEXT("~"); `  
* LOG Category(LogTemp를 이용한 로그 메세지 표현   
* LOG Level(노란색으로 출력되는 로그 메세지를 보여주기 위한 Warning text)    
* String(실제 텍스트 문자열)

UPROPERTY
=============
`UPROPERTY([Specifier], [meta(key=value)]) `   
`UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = Stats) `   
* EditAnywhere : 블루프린트에서 직접 편집하거나 게임 레벨에 배치된 UCLASS객체의 각 인스턴스 편집 가능
  * EditDefaultsOnly : 블루프린트 값은 편집이 가능하나 인스턴스마다는 불가   
  * EditInstanceOnly : 기본 블루프린트에선 안되나 게임 레벨에서 UClass의 객체 인스턴스의 UPROPERTY()매크로에 대해 수정가능   
* BlueprintReadWrite : 블루프린트 다이어그램에서 R/W가 가능한 속성
  * BlueprintReadOnly : C++에서 설정되어야 하고 블루프린트에서 변경 불가
* Category : UPROPERTY에서 반드시 명시되어야 하며, Category=stats로 된 모든 프로퍼티는 editor에서 같은 Stats영역에서 나타남
