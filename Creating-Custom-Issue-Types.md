# Creating Custom Issue Types

Note following instructions work starting with Accessibility Checker 1.1.1 version.

In order to hook into the process of issue gathering there are few things to be done:

* Registering the issue type.
* Hooking to the `process` event of `editor._.a11ychecker.engine`.

In following guide whenever we refer to `editor` variable it's an instance of [`CKEDITOR.editor`](https://docs.ckeditor.com/#!/api/CKEDITOR.editor), and when referring to `a11ychecker` variable it's a `editor._.a11ychecker` member.

## Complete Code Snippet

@todo: this should simply be moved to a codepen, but I can't do it until it's actually hosted somewhere.

Following guide is based on the following code:

```js
var config = {
	on: {
		instanceReady: function() {
			var editor = this,
				a11ychecker = editor._.a11ychecker;

			// Depending on whether it's a dev version or not AC might not yet be available (#246).
			if ( a11ychecker.exec ) {
				a11yCheckerReady( editor )
			} else {
				a11ychecker.once( 'loaded', function() {
					a11yCheckerReady( editor );
				} );
			}

			// This function simply registers meta data of our custom Issues.
			function registerCustomIssueTypes( a11ychecker ) {
				a11ychecker.engine.issueDetails.preferHttpsLinks = {
					title: 'Prefer HTTPS links',
					descr: 'It\'s year ' + ( new Date() ).getFullYear() + ' already - our website uses HTTPS. ' +
						'You should use safe protocol whenever possible.'
				};

				a11ychecker.engine.issueDetails.avoidStrongs = {
					title: 'Avoid strongs',
					descr: 'Our users do not like <strong>strongs</strong>, use <em>emphasize</em> instead 😉'
				};
			}

			function a11yCheckerReady( editor ) {
				var a11ychecker = editor._.a11ychecker;

				registerCustomIssueTypes( a11ychecker );

				a11ychecker.engine.on( 'process', function( evt ) {
					// This is where the actual checking occurs, and this is where you want to report custom issues.
					var Issue = CKEDITOR.plugins.a11ychecker.Issue,
						contentElement = evt.data.contentElement,
						issues = evt.data.issues;

					CKEDITOR.tools.array.forEach( contentElement.find( 'a[href^="http://ckeditor.com"]' ).toArray(), function( link ) {
						issues.addItem( new Issue( {
							originalElement: link,
							testability: Issue.testability.ERROR,
							id: 'preferHttpsLinks'
						}, a11ychecker.engine ) );
					} );

					CKEDITOR.tools.array.forEach( contentElement.find( 'strong' ).toArray(), function( strong ) {
						issues.addItem( new Issue( {
							originalElement: strong,
							testability: Issue.testability.NOTICE,
							id: 'avoidStrongs'
						}, a11ychecker.engine ) );
					} );
				} );
			};
		}
	}
}

CKEDITOR.replace( 'editor1', config );
```

```html
<textarea id="editor1" cols="10" rows="10">
	&lt;p&gt;This is a &lt;a href=&quot;http://ckeditor.com&quot;&gt;http link&lt;/a&gt; that should be changed to a &lt;a href=&quot;https://ckeditor.com&quot;&gt;https link like this.&lt;/a&gt;&lt;/p&gt;
	&lt;p&gt;This &lt;strong&gt;is&lt;/strong&gt; a &lt;strong&gt;sample&lt;/strong&gt; &lt;em&gt;text&lt;/em&gt;.&lt;/p&gt;
</textarea>
```

## Registering Issue Type

Accessibility Checker is designed in a way that issue details (such as title, description and other meta data) are centralized in Accessibility Checker checking engine, and not duplicated for each accessibility issue that occurred.

Issue details should be registered in `a11ychecker.engine.issueDetails` which acts as a dictionary. An example assignment would look like the following:

```js
a11ychecker.engine.issueDetails.avoidStrongs = {
	title: 'Avoid strongs',
	descr: 'Our users do not like <strong>strongs</strong>, use <em>emphasize</em> instead 😉'
}
```

Above code adds a `avoidStrongs` issue type (it's an id that should be used later).

## Hooking to the `process` Event

The `process` event is fired as Accessibility Checker engine starts gathering the issues. It features two important data members:

* `evt.data.contentElement` - that's an element with the editor output. This is where you want to search for your content issues. For more information see `evt.data.contentElement` section below.
* `evt.data.issues` - this is a list of issues that will be later displayed to the end user. You want to add your issues to that particular list.

Look at the example below, it finds a single `strong` element. If present it will simply add one issue (id `avoidStrongs`), anchored to that particular `strong` element.

```js
a11ychecker.engine.on( 'process', function( evt ) {
	var strong = evt.data.contentElement.findOne( 'strong' );

	if ( strong ) {
		issues.addItem( new Issue( {
			originalElement: strong,
			testability: Issue.testability.ERROR,
			id: 'avoidStrongs'
		}, a11ychecker.engine ) );
	}
} );
```

### `data.contentElement`

This is the place (DOM element) where you should look for the content quality issues. This is the place that contains the _output_ of your current CKEditor 4 content.

> Why do we use this "proxy" rather than working directly on editable?

CKEditor 4 often stores elements that are transformed into something different from what you see in editable (widgets, fakeobjects). For that reason the best solution is to check a real output HTML to search for accessibility issues.

Accessibility Checker will automatically mark these issues in the editor editable.