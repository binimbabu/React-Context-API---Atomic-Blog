Context API

Context API is the solution to PROP drilling

Passing state into multiple deeply nested child components which is called Prop Drilling.
Solution to the Prop drilling is directly passing the props to nested child components, which can be done by Context API.
 Context API allows components everywhere in the tree to reach the state context shares.
Context api is the system to pass data throughout the app without manually passing props down the tree. Allows to broadcast global state to the entire app.
First part of the Context API is 'provider', second part is the value and third part is consumers.
Provider : gives all child components access to value and this provider can sit everywhere in the component tree. But its better to place 'Provider' in the top.
Value : Data that we want to make available (usually state and functions). Data we want to broadcast through the 'Provider', so we pass the value to 'Provider'.
Consumers : All components that read the provided context 'value'. Consumers are the components that subscribe to the context. We can create as many 'consumers' as we want.

But when context 'value' changes ( 'value' is updated) all the consumer components will be re-rendered ('value' read components).
When the value used in the child components are updated, then the provider will immediately notify the 'consumers' about the 'value' change and then will re-render those components.

1. Create a new Context

createContext()

'createContext()' will not pass any value, since giving value to this will not update the value since default value is set. So we pass either empty / null inside as an argument createContext(). 'createContext()' will pass a context (as follows).

const PostContext = createContext();

Here 'PostContext' is a component, hence 'PostContext' starts with uppercase.


2. Pass value to context

Place the '<PostContext.Provider>' tag between the component where you have to pass dat here its 'App.js'.
And then pass value to this provider and then value to child components.
Like below

<PostContext.Provider
      value={{
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery: searchQuery,
        setSearchQuery: setSearchQuery,
      }}
    >

the above can replaced also like below since 'searchQuery' and 'setSearchQuery' key and parameter passed is same.

<PostContext.Provider
      value={{
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery,
        setSearchQuery,
      }}
    >



App.js



const PostContext = createContext();
function App() {
  const [posts, setPosts] = useState(() =>
    Array.from({ length: 30 }, () => createRandomPost())
  );
  const [searchQuery, setSearchQuery] = useState("");
  const [isFakeDark, setIsFakeDark] = useState(false);

  // Derived state. These are the posts that will actually be displayed
  const searchedPosts =
    searchQuery.length > 0
      ? posts.filter((post) =>
          `${post.title} ${post.body}`
            .toLowerCase()
            .includes(searchQuery.toLowerCase())
        )
      : posts;

  function handleAddPost(post) {
    setPosts((posts) => [post, ...posts]);
  }

  function handleClearPosts() {
    setPosts([]);
  }

  // Whenever `isFakeDark` changes, we toggle the `fake-dark-mode` class on the HTML element (see in "Elements" dev tool).
  useEffect(
    function () {
      document.documentElement.classList.toggle("fake-dark-mode");
    },
    [isFakeDark]
  );

  return (
    <PostContext.Provider
      value={{
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery: searchQuery,
        setSearchQuery: setSearchQuery,
      }}
    >
      <section>
        <button
          onClick={() => setIsFakeDark((isFakeDark) => !isFakeDark)}
          className="btn-fake-dark-mode"
        >
          {isFakeDark ? "☀️" : "🌙"}
        </button>

        <Header
          posts={searchedPosts}
          onClearPosts={handleClearPosts}
          searchQuery={searchQuery}
          setSearchQuery={setSearchQuery}
        />
        <Main posts={searchedPosts} onAddPost={handleAddPost} />
        <Archive onAddPost={handleAddPost} />
        <Footer />
      </section>
    </PostContext.Provider>
  );
}



3. Consuming the Context



Header.js to be replaced the old one is as follows

Header.js


function Header({ posts, onClearPosts, searchQuery, setSearchQuery }) {
  return (
    <header>
      <h1>
        <span>⚛️</span>The Atomic Blog
      </h1>
      <div>
        <Results posts={posts} />
        <SearchPosts
          searchQuery={searchQuery}
          setSearchQuery={setSearchQuery}
        />
        <button onClick={onClearPosts}>Clear posts</button>
      </div>
    </header>
  );
}



In App.jsx the following code portion as below


<Header
          posts={searchedPosts}
          onClearPosts={handleClearPosts}
          searchQuery={searchQuery}
          setSearchQuery={setSearchQuery}
        />

to be replaced like this

<Header />


To read the value in "Header' component we use 'useContext(PostContext);'
In "Header' component we need only 'onClearPosts'. So destructuring and reading the context value. In 'Header' component does not need 'searchQuery', 'setSearchQuery' and 'posts' (since we need not in parent component (i.e Header) , only required in child components (i.e 'Results', 'SearchPosts'). Consuming the context shown below. 

const { onClearPosts } = useContext(PostContext);


Header.js

function Header() {
  const { onClearPosts } = useContext(PostContext);
  return (
    <header>
      <h1>
        <span>⚛️</span>The Atomic Blog
      </h1>
      <div>
        <Results />
        <SearchPosts />
        <button onClick={onClearPosts}>Clear posts</button>
      </div>
    </header>
  );
}



SearchPosts.js

function SearchPosts() {
  const { searchQuery, setSearchQuery } = useContext(PostContext);
  return (
    <input
      value={searchQuery}
      onChange={(e) => setSearchQuery(e.target.value)}
      placeholder="Search posts..."
    />
  );
}


Results.js

function Results() {
  const { posts } = useContext(PostContext);
  return <p>🚀 {posts.length} atomic posts found</p>;
}







Custom Provider


Duplicate App.js into App-v1.js and add another file 'PostProvider.js'

Splitting the above App.js into another file where we will add a custom Provider with the file 'PostProvider.js'. So, 'PostProvider.js' shown below is a custom context provider component.


PostProvider.js



import { createContext, useState } from "react";
import { faker } from "@faker-js/faker";
const PostContext = createContext();
function createRandomPost() {
  return {
    title: `${faker.hacker.adjective()} ${faker.hacker.noun()}`,
    body: faker.hacker.phrase(),
  };
}
function PostProvider({ children }) {
  const [posts, setPosts] = useState(() =>
    Array.from({ length: 30 }, () => createRandomPost())
  );
  const [searchQuery, setSearchQuery] = useState("");

  // Derived state. These are the posts that will actually be displayed
  const searchedPosts =
    searchQuery.length > 0
      ? posts.filter((post) =>
          `${post.title} ${post.body}`
            .toLowerCase()
            .includes(searchQuery.toLowerCase())
        )
      : posts;

  function handleAddPost(post) {
    setPosts((posts) => [post, ...posts]);
  }

  function handleClearPosts() {
    setPosts([]);
  }
  return (
    <PostContext.Provider
      value={{
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery: searchQuery,
        setSearchQuery: setSearchQuery,
      }}
    >
      {children}
    </PostContext.Provider>
  );
}

export { PostProvider, PostContext };




App.js

function App() {
  const [isFakeDark, setIsFakeDark] = useState(false);
  // Whenever `isFakeDark` changes, we toggle the `fake-dark-mode` class on the HTML element (see in "Elements" dev tool).
  useEffect(
    function () {
      document.documentElement.classList.toggle("fake-dark-mode");
    },
    [isFakeDark]
  );

  return (
    <section>
      <button
        onClick={() => setIsFakeDark((isFakeDark) => !isFakeDark)}
        className="btn-fake-dark-mode"
      >
        {isFakeDark ? "☀️" : "🌙"}
      </button>
      <PostProvider>
        <Header />
        <Main />
        <Archive />
        <Footer />
      </PostProvider>
    </section>
  );
}



'PostProvider' tag in App.js are wrapped around 'Header', 'Main', 'Archive', 'Footer', hence 'Header', 'Main', 'Archive', 'Footer' will be child for 'PostProvider' tag. In 'PostProvider.js' file we have children which will include all of the child components (here 'Header', 'Main', 'Archive', 'Footer' )


Header.js

function Header() {
  const { onClearPosts } = useContext(PostContext);
  return (
    <header>
      <h1>
        <span>⚛️</span>The Atomic Blog
      </h1>
      <div>
        <Results />
        <SearchPosts />
        <button onClick={onClearPosts}>Clear posts</button>
      </div>
    </header>
  );
}


In the above code 'Header.js' we see the following const { onClearPosts } = useContext(PostContext);' where 'useContext(PostContext)' is repeatedly used in each child components like 'Header', 'Main', 'Archive', 'Footer'. To avoid we can create custom hook for 'useContext(PostContext)'.

Add the following code in PostProvider.js


function usePosts() {
  const context = useContext(PostContext);
  return context;
}


Full code PostProvider.js


import { createContext, useContext, useState } from "react";
import { faker } from "@faker-js/faker";
const PostContext = createContext();
function createRandomPost() {
  return {
    title: `${faker.hacker.adjective()} ${faker.hacker.noun()}`,
    body: faker.hacker.phrase(),
  };
}
function PostProvider({ children }) {
  const [posts, setPosts] = useState(() =>
    Array.from({ length: 30 }, () => createRandomPost())
  );
  const [searchQuery, setSearchQuery] = useState("");

  // Derived state. These are the posts that will actually be displayed
  const searchedPosts =
    searchQuery.length > 0
      ? posts.filter((post) =>
          `${post.title} ${post.body}`
            .toLowerCase()
            .includes(searchQuery.toLowerCase())
        )
      : posts;

  function handleAddPost(post) {
    setPosts((posts) => [post, ...posts]);
  }

  function handleClearPosts() {
    setPosts([]);
  }
  return (
    <PostContext.Provider
      value={{
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery: searchQuery,
        setSearchQuery: setSearchQuery,
      }}
    >
      {children}
    </PostContext.Provider>
  );
}

function usePosts() {
  const context = useContext(PostContext);
  if (context === undefined)
    throw new Error("PostCOntext was used outside of the PostProvider");
  return context;
}

export { PostProvider, usePosts };



Then call 'usePosts() function in child components like below


function Header() {
  const { onClearPosts } = usePosts();
  return (
    <header>
      <h1>
        <span>⚛️</span>The Atomic Blog
      </h1>
      <div>
        <Results />
        <SearchPosts />
        <button onClick={onClearPosts}>Clear posts</button>
      </div>
    </header>
  );
}







Advanced State Management

Types of State - state classification can be done based on state accessibility and state domain.
 
1. State accessibility 

In terms of state accessibility we have 2 types of state local state and global state. 
Local state are needed only by one or few components. Local state are only accessible in component and child component.  
Global state are needed by many components in different position of the component tree. Global state are accessible to every component in the application. 

Hint:- To determine whether to use global or local state, if the component was rendered twice should a state update in one of them reflect in the other one ? 
If the answer is No then use Local state, if answer is yes then use global state.

2. State domain

In terms of state domain we have 2 types of states remote state and UI state.
Remote state used where all application data loaded from a remote server (API). Remote state is usually asynchronous since needs re-fetching and updating.
UI state uses everything else like theme, list filters, form data etc. UI state are synchronous and stored in the application. Ui state doesn't interact with server.



Where to place state

Local state placed in local component, using useState, useReducer or useRef
To place state in multiple related components we use Parent component by lifting the state up, using useState, useReducer or useRef.
For state in multiple related components we place the state in context, tools used Context API + useState or useReducer and the Global state is used (preferably UI state). To update state we use useState or useReducer. Context API not suitable for handling Remote state.
Global state (remote or UI) can be placed in 3rd party library like Redux, React Query, SWR, Zustand. 
URL is a best place to place Global state and tool used in React Router. Global state used when passing between pages using React Router.
Browser for placing states using tools like localstorage, session storage etc and this stores data in user's browser.



Local state (UI state) - useState, useReducer, useRef

Local state (Remote state) - Mostly used in large application. fetch + useEffect + useState/useReducer

Global state (Remote state) - for larger applications - Context API + useState/useReducer
Reducux , Zustard, Recoil
React Query, SWR, RK Query

Global state (UI state) - Context API + useState/useReducer
Reducux , Zustard, Recoil
React Router







Optimizing Context in Re-renders

To prevent wasted renders from Context API.

Note: Check "Atomic Blog" project

Need to optimize the Context API only if the three things are true at same time
1. State in the context needs to change all the time.
2. Context has many consumers.
3. If the Application is slow and laggy.

So above 3 are true then only we need to optimize context api.
In the following we pass children into the component. SO what we render here is the 'children' that we pass in.

 <PostContext.Provider
      value={{
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery: searchQuery,
        setSearchQuery: setSearchQuery,
      }}
    >
      {children}
    </PostContext.Provider>


So, the 'children' we pass here as follows

 <PostProvider>
        <Header />
        <Main />
        <Archive />
        <Footer />
 </PostProvider>


Bu these children are not all automatically re-rendered because they were already created before they were actually passed into this 'PostProvider' component.

IN developer tools There is a tab called 'Profiler' in that start recording and then search in the application something and stop recording. Here we can see again that these components Main, Posts and Footer are not automatically re-rendered. This is a good optimization technique (following technique).

<PostContext.Provider
      value={{
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery: searchQuery,
        setSearchQuery: setSearchQuery,
      }}
    >
      <section>
        <button
          onClick={() => setIsFakeDark((isFakeDark) => !isFakeDark)}
          className="btn-fake-dark-mode"
        >
          {isFakeDark ? "☀️" : "🌙"}
        </button>

        <Header />
        <Main />
        <Archive />
        <Footer />
      </section>
    </PostContext.Provider>


Because the components 'Main', Posts' and 'Footer' will be re-rendered only if we changed the state inside that context. So, this optimization is happening. If we are not doing it then we should memo all of the direct children of that context. Wrap the 'Header', 'Main' and 'Footer' component all into a memo. So, memorizing those components do not automatically re-render once we update the state in the context.
The color theme  changed hence all the components in 'PostContext' context api changed. For example, the theme changed hence 'Main' component changed. 'List' component actually rendered because the context changed. 'List' component has nothing to do with the theme color change but still all the components that consume the context did now re-render because of context. Similarly, for components like 'Posts', 'Archive' re-rendered due to context api (i.e 'PostContext') change. All the components re-rendered because the parent component re-rendered.

<PostContext.Provider
      value={{
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery: searchQuery,
        setSearchQuery: setSearchQuery,
      }}
    >
      <section>
        <button
          onClick={() => setIsFakeDark((isFakeDark) => !isFakeDark)}
          className="btn-fake-dark-mode"
        >
          {isFakeDark ? "☀️" : "🌙"}
        </button>

        <Header />
        <Main />
        <Archive />
        <Footer />
      </section>
    </PostContext.Provider>


In the above section in that the following code snippet is an object.

  value={{
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery: searchQuery,
        setSearchQuery: setSearchQuery,
      }}


And this 'PostContext.Provider' is a child element of the App component. Therefore, the app component re-renders then this 'PostContext.Provider' re-renders as well. Therefore the above object will be recreated. So, if the object will be recreated it means the context value has changed and therefore all the components that consume that context are going to be re-rendered. Solution to this is to memorize this object.

 const value = useMemo(()=>{
    return {
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery: searchQuery,
        setSearchQuery: setSearchQuery,
      }
  }, [searchedPosts, searchQuery]);


 <PostContext.Provider
      value={value}
    >
      {children}
    </PostContext.Provider>

This fix will re-render caused by context api. But when theme changed then the components gets re-rendered because the Main changed. So, memorizing here did not prevent waste re-render of the components.
If we want to pass 'handleAddPost' and 'handleClearPosts' in the dependency array of 'value' useMemo (above) then ' this 2 functions (i.e 'handleAddPost' and 'handleClearPosts') need to be wrapped in 'useCallback' because otherwise wasted re-renders of unwanted components will happen.


src/PostProvider.js

import { createContext, useContext, useState } from "react";
import { faker } from "@faker-js/faker";
const PostContext = createContext();
function createRandomPost() {
  return {
    title: `${faker.hacker.adjective()} ${faker.hacker.noun()}`,
    body: faker.hacker.phrase(),
  };
}
function PostProvider({ children }) {
  const [posts, setPosts] = useState(() =>
    Array.from({ length: 30 }, () => createRandomPost()),
  );
  const [searchQuery, setSearchQuery] = useState("");

  // Derived state. These are the posts that will actually be displayed
  const searchedPosts =
    searchQuery.length > 0
      ? posts.filter((post) =>
          `${post.title} ${post.body}`
            .toLowerCase()
            .includes(searchQuery.toLowerCase()),
        )
      : posts;

  function handleAddPost(post) {
    setPosts((posts) => [post, ...posts]);
  }

  function handleClearPosts() {
    setPosts([]);
  }

  const value = useMemo(() => {
    return {
      posts: searchedPosts,
      onAddPost: handleAddPost,
      onClearPosts: handleClearPosts,
      searchQuery: searchQuery,
      setSearchQuery: setSearchQuery,
    };
  }, [searchedPosts, searchQuery]);
  return <PostContext.Provider value={value}>{children}</PostContext.Provider>;
}

function usePosts() {
  const context = useContext(PostContext);
  if (context === undefined)
    throw new Error("PostCOntext was used outside of the PostProvider");
  return context;
}

export { PostProvider, usePosts };


If we memorize the 'Main' component, following code snippet shows using memo function

const Main = memo(function Main() {
  return (
    <main>
      <FormAddPost />
      <Posts />
    </main>
  );
}
);

So, 'Main', 'Posts' and 'List' component are not re-rendered anymore.


src/App.js


import { useEffect, useState, useContext } from "react";
import { faker } from "@faker-js/faker";
import { PostProvider, usePosts } from "./PostProvider";
function createRandomPost() {
  return {
    title: `${faker.hacker.adjective()} ${faker.hacker.noun()}`,
    body: faker.hacker.phrase(),
  };
}
function App() {
  const [isFakeDark, setIsFakeDark] = useState(false);
  // Whenever `isFakeDark` changes, we toggle the `fake-dark-mode` class on the HTML element (see in "Elements" dev tool).
  useEffect(
    function () {
      document.documentElement.classList.toggle("fake-dark-mode");
    },
    [isFakeDark],
  );

  return (
    <section>
      <button
        onClick={() => setIsFakeDark((isFakeDark) => !isFakeDark)}
        className="btn-fake-dark-mode"
      >
        {isFakeDark ? "☀️" : "🌙"}
      </button>
      <PostProvider>
        <Header />
        <Main />
        <Archive />
        <Footer />
      </PostProvider>
    </section>
  );
}

function Header() {
  const { onClearPosts } = usePosts();
  return (
    <header>
      <h1>
        <span>⚛️</span>The Atomic Blog
      </h1>
      <div>
        <Results />
        <SearchPosts />
        <button onClick={onClearPosts}>Clear posts</button>
      </div>
    </header>
  );
}

function SearchPosts() {
  const { searchQuery, setSearchQuery } = usePosts();
  return (
    <input
      value={searchQuery}
      onChange={(e) => setSearchQuery(e.target.value)}
      placeholder="Search posts..."
    />
  );
}

function Results() {
  const { posts } = usePosts();
  return <p>🚀 {posts.length} atomic posts found</p>;
}

const Main = memo(function Main() {
  return (
    <main>
      <FormAddPost />
      <Posts />
    </main>
  );
});

function Posts() {
  return (
    <section>
      <List />
    </section>
  );
}

function FormAddPost() {
  const { onAddPost } = usePosts();
  const [title, setTitle] = useState("");
  const [body, setBody] = useState("");

  const handleSubmit = function (e) {
    e.preventDefault();
    if (!body || !title) return;
    onAddPost({ title, body });
    setTitle("");
    setBody("");
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={title}
        onChange={(e) => setTitle(e.target.value)}
        placeholder="Post title"
      />
      <textarea
        value={body}
        onChange={(e) => setBody(e.target.value)}
        placeholder="Post body"
      />
      <button>Add post</button>
    </form>
  );
}

function List() {
  const { posts } = usePosts();
  return (
    <ul>
      {posts.map((post, i) => (
        <li key={i}>
          <h3>{post.title}</h3>
          <p>{post.body}</p>
        </li>
      ))}
    </ul>
  );
}

function Archive() {
  // Here we don't need the setter function. We're only using state to store these posts because the callback function passed into useState (which generates the posts) is only called once, on the initial render. So we use this trick as an optimization technique, because if we just used a regular variable, these posts would be re-created on every render. We could also move the posts outside the components, but I wanted to show you this trick 😉
  const { onAddPost } = usePosts();
  const [posts] = useState(() =>
    // 💥 WARNING: This might make your computer slow! Try a smaller `length` first
    Array.from({ length: 10000 }, () => createRandomPost()),
  );

  const [showArchive, setShowArchive] = useState(false);

  return (
    <aside>
      <h2>Post archive</h2>
      <button onClick={() => setShowArchive((s) => !s)}>
        {showArchive ? "Hide archive posts" : "Show archive posts"}
      </button>

      {showArchive && (
        <ul>
          {posts.map((post, i) => (
            <li key={i}>
              <p>
                <strong>{post.title}:</strong> {post.body}
              </p>
              <button onClick={() => onAddPost(post)}>Add as new post</button>
            </li>
          ))}
        </ul>
      )}
    </aside>
  );
}

function Footer() {
  return <footer>&copy; by The Atomic Blog ✌️</footer>;
}

export default App;



If there are many components that are subscribed to a context so that read data from a context it will become problematic to have so many variables inside the context value. Because as soon as we change one of these states like 'posts', 'searchQuery', then all the components that read atleast one of these five values (i.e 'posts', ''handleAddPost', 'handleClearPosts', 'searchQuery', 'setSearchQuery') will get re-rendered. So, following code snippet is not an ideal way.


<PostContext.Provider
      value={{
        posts: searchedPosts,
        onAddPost: handleAddPost,
        onClearPosts: handleClearPosts,
        searchQuery: searchQuery,
        setSearchQuery: setSearchQuery,
      }}
    >
      <section>
        <button
          onClick={() => setIsFakeDark((isFakeDark) => !isFakeDark)}
          className="btn-fake-dark-mode"
        >
          {isFakeDark ? "☀️" : "🌙"}
        </button>

        <Header />
        <Main />
        <Archive />
        <Footer />
      </section>
    </PostContext.Provider> 



So, it is better to create one context api per state, like 'posts' will have one context, so as for 'searchQuery' also have another context. So, using different context for each will help in the sense because when 'searchQuery' changes the 'posts' context api will not change because they are both in different context api henc ethe component related to 'posts' state will not be re-rendered when 'searchQuery' context api changes.
