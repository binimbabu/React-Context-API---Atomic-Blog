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
