UI에서 setState()를 통한 UI 강제 업데이트는 ?

setState의 문제점
1. 불필요한 리빌드

````
Checkbox(
  value: todoObject.isDone,
  onChanged: (bool? value) {
    widget.viewModel.toggleCompleted(todoObject.todoId);
    setState(() {});  // 불필요한 전체 위젯 리빌드
  },
)
````
- 전체 위젯을 다시 빌드하여 성능 저하되고, 실제로 변경된 부분만 업데이트하지 않음

2. 상태 관리의 일관성 부족
뷰모델의 notifyListeners();와 UI의 setState가 혼재하여 상태 변경의 추적이 어려워지고 디버깅이 어려워집니다.
