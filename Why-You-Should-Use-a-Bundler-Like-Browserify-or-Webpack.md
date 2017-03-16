## Issue

Many of Mithril examples as well as other JavaScript libraries use require(). I am a frontend developer and have
no interest in require() or nodejs.

## Solution

The time has come to all of us that the require() is now a norm; whether or not you are dealing with node.js or in &lt;script&gt; style JavaScript, you will sooner or later have to deal with the require() style.

There has been require.js, but there are many other solutions like [[Browserify|http://browserify.org/]], System.js, Webpack and many others. I am starting to use Browsrify as it appears to be the simplest way to work this in a few command lines.

### Working with Require in TypeScript 2.x or later

Instead of require() you would use "import" statement in Typescript.

For Mithril, you will first need to install the Types definitions using npm first.

Then,

In your source, whenever you need to use Mithril, you will need to import the Mithril and Mithril Stream definitions like this;

    import * as m from "mithril";
    import * as s from "mithril/stream"

Once that's done, you can do things like;

    import sm = Stream.Stream;  // aliasing Stream.stream as sm

    class TestCompo implements m.Component<{},{}> {
       s: Stream.Stream<string>; // Stream.Stream fully qualifed
       t: sm<string>; // Use the alias as defined above.
       view(vnode: m.Vnode<{}, {}>) {
           this.s = Stream<string>();
           this.t = Stream("Hello");
        }
    }

Note that in this example Mithril is imported as "m", but you can import that as any symbol you would like.




