# Java 教材 全テーマ監査記録（2026-12）

Issue #11「全テーマを JLS / Javadoc と照合してレビューし、レビュー記録を残す」に対応した記録です。
対象は `src/data/lessons.ts` に登録された 55 テーマすべてで、教材の中心的な主張を Java 21 の仕様（JLS SE 21）と
JDK 21 の Javadoc / JEP に照合しました。コードは `examples` モジュールのテストで実際に実行して確認しています。

## 判定の凡例

- **問題なし**: 中心的な主張・表示・ソース・テストが仕様と一致。
- **修正済み**: 表示文言・メタデータ・テストのいずれかに仕様とのずれがあり、本 PR で修正した。
- **未解決**: 仕様と矛盾し、修正方針を決められなかったもの（今回は 0 件）。

## サマリ

| 区分 | 件数 |
| --- | --- |
| 対象テーマ | 55 |
| 問題なし | 37 |
| 修正済み | 18 |
| 未解決 | 0 |

主な修正は次の 4 種類です。

1. **表示とテストの不一致**: 実際のテストが検証していない値・キーを表示していた（list/add、map/compute-if-absent、optional/or-else、string/string-builder、generics/extends-super、generics/type-erasure など）。
2. **仕様の言い過ぎ**: 「仕様で保証される範囲」と「実装依存の観測」を混同していた（numbers/integer-cache、map/mutable-key、map/hash-collision-contract）。
3. **バージョン表記のずれ**: 使用 API の導入バージョンより古い `version` を表示していた（exception/checked-unchecked、concurrency/completable-future-join、concurrency/executor-future-exception）。
4. **テストの環境依存・命名**: カレントディレクトリ依存のファイルパス、メソッド名と異なる `testName`、実装と名前が合わないメソッド名（exception/checked-unchecked、sorted-set/comparator-equivalence、stream/to-map-duplicate-key、concurrency/executor-future-exception）。

## テーマ別の確認結果

「根拠」列のリンクは、そのテーマの中心的な主張を直接支える仕様・API ドキュメントです。

| # | テーマ（slug） | 判定 | 根拠 | 確認内容・修正点 |
| --- | --- | --- | --- | --- |
| 1 | string/equals | 問題なし | [JLS 15.21.3](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.21.3), [String#equals](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html#equals(java.lang.Object)) | リテラル同士の `==` と `equals` の違い、`new String` との比較を確認。 |
| 2 | string/is-blank | 修正済み | [String#isBlank](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html#isBlank()) | 主張は正しい。`null` を扱わないテーマなのにタグに `null` があったため削除。 |
| 3 | string/string-builder | 修正済み | [StringBuilder#append](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html#append(java.lang.String)) | テストは「同じインスタンスを返す」ことを検証しているのに、表示の actual が別テストの `builder.toString()` になっていた。actual を `true` に修正。 |
| 4 | list/add | 修正済み | [List#add](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html#add(E)) | テストは空リストへ 10 を追加して `[10]` を検証。表示が `[1, 2, 3]` と不一致だったため修正。 |
| 5 | list/list-of | 修正済み | [List.of](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html#of(E...)) | 「不変」は要素まで不変と誤読しやすい。unmodifiable であり要素の可変性は別、と note を修正。 |
| 6 | list/arrays-as-list | 問題なし | [Arrays.asList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html#asList(T...)) | 固定長・配列共有・`set` の書き戻しをテストで確認。 |
| 7 | map/compute-if-absent | 修正済み | [Map#computeIfAbsent](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html#computeIfAbsent(K,java.util.function.Function)) | テストのキーは `/java/list/add`。表示が `java` になっていたため修正。 |
| 8 | numbers/integer-cache | 修正済み | [Integer.valueOf](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Integer.html#valueOf(int)) | キャッシュが保証されるのは -128〜127。128 の `false` は HotSpot の既定の観測であり仕様保証ではない。title / oneLine / checks / note / outcome / testName を「保証範囲」と「実装依存」に分けて修正。 |
| 9 | bigdecimal/equals-vs-compare-to | 問題なし | [BigDecimal#equals](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html#equals(java.lang.Object)), [compareTo](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html#compareTo(java.math.BigDecimal)) | scale を含める `equals` と値だけの `compareTo` の差を確認。 |
| 10 | record/equals | 問題なし | [JLS 8.10.3](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.10.3), [Record](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Record.html) | 全 component から `equals` / `hashCode` が導出されることを確認。 |
| 11 | equality/equals-hash-code | 問題なし | [Object#hashCode](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html#hashCode()) | equals が true なら hashCode が一致する契約を確認。 |
| 12 | optional/or-else | 修正済み | [Optional#orElse](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html#orElse(T)) | テストの既定値は `"anonymous"`。表示の `"guest"` と不一致だったため修正。 |
| 13 | optional/or-else-get | 修正済み | [Optional#orElseGet](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html#orElseGet(java.util.function.Supplier)) | `orElse` の引数は値の有無にかかわらず先に評価される。oneLine を「先に評価」と明確化。 |
| 14 | optional/map-flat-map | 問題なし | [Optional#map](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html#map(java.util.function.Function)), [flatMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html#flatMap(java.util.function.Function)) | `map` の二重 Optional と `flatMap` の平坦化を確認。 |
| 15 | stream/filter | 問題なし | [Stream#filter](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html#filter(java.util.function.Predicate)) | 条件に合う要素だけが残ることを確認。 |
| 16 | stream/lazy-evaluation | 問題なし | [Stream パッケージ](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html) | 中間操作が終端操作まで実行されないことを確認。 |
| 17 | stream/to-list | 問題なし | [Stream#toList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html#toList()) | 戻り List が unmodifiable、`@since 16` を確認。version も 16+。 |
| 18 | exception/assert-throws | 問題なし | [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/#writing-tests-assertions) | `assertThrows` で例外型を契約として検証。 |
| 19 | exception/checked-unchecked | 修正済み | [JLS 11.2](https://docs.oracle.com/javase/specs/jls/se21/html/jls-11.html#jls-11.2), [Files#readString](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html#readString(java.nio.file.Path)) | `Files.readString` は Java 11 以降。version を 11+ に修正。また `Path.of("missing-file.txt")` は実行ディレクトリに同名ファイルがあると失敗するため、一時ディレクトリ配下の一意なパスに変更。 |
| 20 | generics/extends | 問題なし | [JLS 4.5.1](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.5.1) | 上限境界ワイルドカードで読み取れることを確認。 |
| 21 | generics/extends-super | 修正済み | [JLS 4.5.1](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.5.1) | テストが検証する変数名は `numbers`。表示の `target` と不一致だったため修正。 |
| 22 | datetime/localdate-localdatetime | 問題なし | [LocalDate](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/LocalDate.html), [LocalDateTime](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/LocalDateTime.html) | `atStartOfDay` が 00:00 を返すことを確認。 |
| 23 | resources/try-with-resources | 問題なし | [JLS 14.20.3](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20.3) | 複数リソースが宣言と逆順に close されることを確認。 |
| 24 | map/mutable-key | 修正済み | [Map Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html) | キー変更後の検索失敗はこの入力での実演であり、Map の仕様は「equals 比較に影響する変更後の動作を規定しない」。oneLine / checks / note に仕様上の限界を明記。 |
| 25 | bigdecimal/rounding-mode | 問題なし | [BigDecimal#setScale](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html#setScale(int,java.math.RoundingMode)), [RoundingMode](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/RoundingMode.html) | DOWN / UP の結果を確認。 |
| 26 | optional/of-nullable | 問題なし | [Optional#ofNullable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html#ofNullable(T)) | null が empty になること、`of(null)` が NPE になることを確認。 |
| 27 | map/hash-collision-contract | 修正済み | [Map Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html), [Object#hashCode](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html#hashCode()) | 契約違反時の検索結果は仕様で保証されない。oneLine / checks / note を「この入力での実演」「保証されない」に修正。 |
| 28 | bigdecimal/from-double | 問題なし | [BigDecimal(double)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html#%3Cinit%3E(double)) | 2 進浮動小数点の完全展開と `valueOf` の差を確認。 |
| 29 | optional/api-design | 問題なし | [Optional Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html) | 「主に戻り値用」という設計意図と、引数 null の NPE を確認。 |
| 30 | string/code-point-count | 問題なし | [String#length](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html#length()), [codePointCount](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html#codePointCount(int,int)) | サロゲートペアを含む文字列で length と codePointCount が異なることを確認。 |
| 31 | string/unicode-normalization | 問題なし | [Normalizer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/Normalizer.html) | NFC / NFD の equals が false、正規化後に true になることを確認。 |
| 32 | map/null-value | 問題なし | [Map#get](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html#get(java.lang.Object)), [containsKey](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html#containsKey(java.lang.Object)) | `get` の null だけでは未登録と null 値を区別できないことを確認。 |
| 33 | list/of-null | 問題なし | [List.of](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html#of(E...)) | null 要素を許可しないことを確認。 |
| 34 | stream/single-use | 問題なし | [Stream Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html) | 終端操作後の再利用が IllegalStateException になることを確認。 |
| 35 | datetime/daylight-saving-arithmetic | 問題なし | [ZonedDateTime#plusDays](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/ZonedDateTime.html#plusDays(long)), [plusHours](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/ZonedDateTime.html#plusHours(long)) | America/New_York の DST 開始日で plusDays と plusHours が異なることを確認。 |
| 36 | record/array-equality | 問題なし | [Record Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Record.html), [JLS 8.10.3](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.10.3) | 配列 component が参照比較になり、`Arrays.equals` で値比較できることを確認。 |
| 37 | language/sealed-switch | 問題なし | [JLS 14.30](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.30), [JEP 441](https://openjdk.org/jeps/441) | sealed 型の全許可サブタイプを default なしで網羅できることを確認。 |
| 38 | concurrency/virtual-thread-thread-local | 修正済み | [ThreadLocal](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ThreadLocal.html), [JEP 444](https://openjdk.org/jeps/444) | 主張は正しいが、「仮想スレッドも ThreadLocal 自体は使えるが通常の ThreadLocal は継承されない」ことを note に補足。 |
| 39 | concurrency/completable-future-join | 修正済み | [CompletableFuture#failedFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html#failedFuture(java.lang.Throwable)), [join](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html#join()) | `failedFuture` は Java 9 以降。version を 9+ に修正（join 自体は 8）。 |
| 40 | concurrency/concurrent-hash-map-null | 問題なし | [ConcurrentHashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html) | null キー・null 値が NPE になることを確認。 |
| 41 | generics/type-erasure | 修正済み | [JLS 4.6](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.6) | 表示の `ArrayList<String>.class` は Java の構文として不正。テストが使う `words.getClass() == numbers.getClass()` に修正。 |
| 42 | sorted-set/comparator-equivalence | 修正済み | [TreeSet](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeSet.html) | `testName` が大文字始まりでテストメソッド名（小文字始まり）と一致していなかったため修正。 |
| 43 | collections/defensive-copy | 問題なし | [List#copyOf](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html#copyOf(java.util.Collection)) | コンストラクタでのコピーと、公開 List の変更不可を確認。 |
| 44 | collections/view-vs-copy | 問題なし | [Collections#unmodifiableList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html#unmodifiableList(java.util.List)), [List#copyOf](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html#copyOf(java.util.Collection)) | view が元の変更を反映し、copy が反映しないことを確認。 |
| 45 | stream/to-map-duplicate-key | 修正済み | [Collectors#toMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Collectors.html#toMap(java.util.function.Function,java.util.function.Function)) | メソッド名 `keepingLast` が実装（`BinaryOperator.maxBy`）と不一致。`keepingLonger` に改名し、テストの呼び出しも更新。 |
| 46 | language/enum-identity | 問題なし | [JLS 8.9](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.9) | enum 定数が同一インスタンスであることを確認。 |
| 47 | language/runtime-annotation | 問題なし | [Retention](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/annotation/Retention.html), [RetentionPolicy](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/annotation/RetentionPolicy.html) | RUNTIME 保持の注釈を reflection で読めることを確認。 |
| 48 | language/static-initialization-order | 問題なし | [JLS 12.4.2](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.4.2) | static field がテキスト順に初期化されることをイベント順で確認。 |
| 49 | language/overload-resolution | 問題なし | [JLS 15.12.2](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12.2) | widening が boxing より先に選ばれることを確認。 |
| 50 | language/varargs-array | 問題なし | [JLS 15.12.4.2](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12.4.2) | 配列を直接渡すとコピーされず、呼び出し側の変更が反映されることを確認。 |
| 51 | numbers/null-unboxing | 問題なし | [JLS 5.1.8](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html#jls-5.1.8) | null の Integer の unboxing が NPE になることを確認。 |
| 52 | string/pool | 問題なし | [JLS 3.10.5](https://docs.oracle.com/javase/specs/jls/se21/html/jls-3.html#jls-3.10.5) | リテラル同士の同一参照、`new String` の別参照、`intern` の同一参照を確認。 |
| 53 | concurrency/executor-future-exception | 修正済み | [Future#get](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html#get()), [ExecutorService](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html) | テストが try-with-resources（`ExecutorService.close()` は Java 19 以降）を使っており、version 8+ と矛盾していた。try/finally + `shutdown()` に変更して 8+ と整合。 |
| 54 | concurrency/interrupt-clears-flag | 問題なし | [Thread#interrupted](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html#interrupted()) | `Thread.interrupted()` がフラグを clear することを確認。 |
| 55 | concurrency/synchronized-reentrant | 問題なし | [JLS 17.1](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.1) | 同一スレッドが同じ monitor へ再入できることを確認。 |

## 参照した仕様・ドキュメント

- JLS SE 21 目次: <https://docs.oracle.com/javase/specs/jls/se21/html/index.html>
- JDK 21 Javadoc 目次: <https://docs.oracle.com/en/java/javase/21/docs/api/>
- JEP 395 Records: <https://openjdk.org/jeps/395>
- JEP 409 Sealed Classes: <https://openjdk.org/jeps/409>
- JEP 441 Pattern Matching for switch: <https://openjdk.org/jeps/441>
- JEP 444 Virtual Threads: <https://openjdk.org/jeps/444>

## 検証

`examples` モジュールのテストは 89 件すべて成功しています（`npm run test:java`）。サイト側は `npm run typecheck`、
`npm run build`、`npm run verify:links` で確認し、いずれも成功しました（本 PR の CI でも同じコマンドを実行）。
