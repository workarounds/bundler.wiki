```java
public class Bundler {
  public static void inject(BookDetailActivity bookDetailActivity) {
    BookDetailActivityBundler.Parser parser = BookDetailActivityBundler.parse(bookDetailActivity.getIntent());
    if(!parser.isNull()) {
      parser.into(bookDetailActivity);
    }
  }

  public static BookDetailActivityBundler.Builder bookDetailActivity(long id, String book) {
    return BookDetailActivityBundler.build().id(id).book(book);
  }

  public static Bundle saveState(BookDetailActivity bookDetailActivity, Bundle bundle) {
    return BookDetailActivityBundler.saveState(bookDetailActivity, bundle);
  }

  public static void restoreState(BookDetailActivity bookDetailActivity, Bundle bundle) {
    BookDetailActivityBundler.restoreState(bookDetailActivity, bundle);
  }
}
```