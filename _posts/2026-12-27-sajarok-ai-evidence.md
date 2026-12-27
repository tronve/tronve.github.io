---
title: "AI가 인용한 문장이 원문에 없을 때"
description: "회고를 스토리 카드로 정리해 주는 사자록에서, AI가 지어낸 근거를 서버가 걸러 내고 느린 AI 호출을 DB 트랜잭션에서 떼어 낸 기록"
date: 2026-12-27 13:00:00 +0900
categories: [백엔드]
tags: [spring-boot, openai, llm, transaction, hackathon]
image:
  path: /assets/img/covers/sajarok-evidence.webp
  alt: "AI가 준 인용문을 원문과 대조해 없는 문장은 버린다"
---

**사자록**은 동아리 활동의 회고를 쓰면 AI가 질문을 던지고, 답을 모아 스토리 카드로 정리해 주는 서비스다. 멋쟁이사자처럼 중앙대 자체 해커톤에서 백엔드 세 명이 만들었다. 나는 회고, AI 질문, 스토리 카드, 프로젝트 기록을 맡았고 PR 29건을 올렸다. 코드는 [Sajahou_back](https://github.com/likelion14th-Sajahou/Sajahou_back)에 있다.

## 근거라면서 원문에는 없었다

AI 질문에는 "회고의 이 문장을 보고 물었다"는 근거를 함께 보여 준다. 그런데 근거로 나온 문장이 원문에 없거나, 첨부한 PDF에서 나온 문장인데 출처가 "내 자료"로 표시되는 일이 있었다.

모두 지어낸 문장은 아니었다. 이유가 섞여 있었다.

- PDF에서 뽑은 글은 줄 끝에서 단어가 잘린다. 원문은 `예\n시이며`인데 AI는 `예시이며`로 붙여 쓴다.
- 프롬프트에 넣은 칸 이름까지 옮긴다. `실습: 사용성 테스트를 했다`처럼 `실습:`이 따라온다.
- 출처 번호를 비우거나 다른 번호를 적는다.
- 정말로 없는 문장을 만든다.

## 서버가 원문과 대조한다

글자 그대로 비교하면 멀쩡한 인용까지 버리게 되고, 느슨하게 비교하면 지어낸 문장이 통과한다. 그래서 의미에 영향을 주지 않는 차이만 지우고 비교했다.

```java
private static String match(String original, String quote) {
  String compactOriginal = compact(original);          // 공백과 줄바꿈을 모두 뺀다
  String stripped = quote.strip();
  if (compactOriginal.contains(compactQuote(stripped))) {
    return stripped;
  }
  String unlabeled = LABEL.matcher(stripped).replaceFirst("").strip();  // "실습: " 같은 칸 이름
  if (!unlabeled.equals(stripped)
      && !compactQuote(unlabeled).isEmpty()
      && compactOriginal.contains(compactQuote(unlabeled))) {
    return unlabeled;
  }
  return null;                                         // 원문에 없는 문장
}
```

출처도 AI가 적은 번호를 믿지 않는다. 그 번호의 자료를 먼저 보고, 없으면 사용자가 쓴 글과 다른 첨부를 차례로 찾아 문장이 실제로 있는 곳을 출처로 삼는다.

테스트에는 통과해야 할 문장과 떨어져야 할 문장을 함께 넣었다. 원문이 "6명 중 4명"이면 "6명 중 5명"이라고 고쳐 쓴 인용은 떨어져야 한다.

근거가 모두 사라진 질문은 준비해 둔 고정 질문으로 바꾸고 로그를 남긴다. [온담](/posts/ondam-backend-retro/)에서 조용한 폴백이 장애를 숨긴 적이 있어서, 대체 동작에는 꼭 흔적을 남기기로 했다.

## AI를 기다리는 동안 커넥션을 놓아준다

AI 응답은 최대 50초까지 걸렸다. 서비스 메서드 전체가 트랜잭션이라 그동안 DB 커넥션을 붙잡고 있었다. 몇 명만 동시에 눌러도 AI와 상관없는 요청까지 멈출 수 있는 구조였다.

AI를 부르는 메서드는 `@Transactional(propagation = NOT_SUPPORTED)`로 트랜잭션 없이 돌리고, 결과 저장은 다른 클래스의 짧은 트랜잭션으로 옮겼다. 클래스를 나눈 데는 이유가 있다. Spring의 트랜잭션은 프록시로 동작해서, 같은 클래스 안에서 부르면 설정이 적용되지 않는다.

그 결과 AI가 실패해도 사용자가 쓴 글은 저장된다. AI가 지어 주는 제목만 빈칸으로 남는다.

## 버튼을 여러 번 누르면

기다리다 답답해서 버튼을 다시 누르면 AI가 또 실행됐다. 같은 대상의 작업이 이미 돌고 있으면 `409`를 돌려주는 잠금을 넣었다.

```java
public <T> T run(String key, Supplier<T> action) {
  if (!activeKeys.add(key)) {
    throw new BusinessException(ErrorCode.AI_IN_PROGRESS);
  }
  try {
    return action.get();
  } finally {
    activeKeys.remove(key);
  }
}
```

이 잠금은 서버 메모리에 있어서 서버가 한 대일 때만 맞다. 서버를 늘리면 DB나 Redis를 쓰는 잠금으로 옮겨야 한다. 해커톤에서는 한 대로 충분했고, 그 전제를 기록으로 남겨 두었다.

## 배운 점

AI의 출력은 사용자 입력과 똑같이 검증해야 한다. 검증에 실패했을 때 무엇을 보여 줄지까지 정해 두어야 서비스가 흔들리지 않는다.
