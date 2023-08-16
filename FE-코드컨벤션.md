<h3>1. 네이밍</h3>
<p><strong><strong><strong><strong>변수, 함수</strong></strong></strong></strong></p>
<p>변수명, 함수명은 <code>camelCase</code>로 한다.</p>
<pre><code class="language-jsx">const myObject = {};

const myFunction = () =&gt; {};
</code></pre>
<p><strong><strong><strong>상수</strong></strong></strong></p>
<p>상수명은 <code>SNAKE_CASE</code>로 한다.</p>
<pre><code class="language-jsx">const MY_OBJECT = {};
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>컴포넌트, 타입</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></p>
<p>컴포넌트명, 타입명은 <code>PascalCase</code>로 한다.</p>
<pre><code class="language-jsx">const MyComponent = () =&gt; { ... };

interface MyType { ... };
</code></pre>
<p><strong>컴포넌트 props</strong></p>
<p>컴포넌트 Props 타입명은 <code>컴포넌트 이름</code> + <code>Props</code>로 한다.</p>
<pre><code class="language-jsx">interface MyComponentProps { ... }
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong>Boolean</strong></strong></strong></strong></strong></strong></strong></p>
<p><code>Boolean</code> 타입 변수는 <code>is</code>, <code>has</code>, <code>can</code>과 같은 접두사를 붙인다.</p>
<pre><code class="language-jsx">const isChecked = false;
const hasImage = true;
const canClick = false;
</code></pre>
<p><strong>이벤트 핸들러</strong></p>
<p>이벤트 핸들러명은 <code>handle--*</code> prefix를 가진다.</p>
<pre><code class="language-jsx">const handleModalOpen = () =&gt; { ... }
</code></pre>
<p>props로 넘길 때는 <code>on--*</code> prefix를 사용한다.</p>
<pre><code class="language-jsx">&lt;Modal onModalOpen={handleModalOpen} /&gt;
</code></pre>
<p><strong><strong><strong><strong>api</strong></strong></strong></strong></p>
<p>api 함수명은 각 api HTTP 메소드 명을 prefix로 사용한다.</p>
<pre><code class="language-jsx">const getUserName = () =&gt; { ... }

const postReview = () =&gt; { ... }

const deleteReview = () =&gt; { ... }
</code></pre>
<p><strong>html 태그에 따른 스타일 컴포넌트 네이밍</strong></p>
<p>모든 스타일 컴포넌트의 이름에는 기능을 암시하는 단어를 사용한다.</p>


스타일 컴포넌트 네이밍 | 의미
-- | --
Layout | 최상위 레아웃을 설정할 때 사용한다.
Container | 여러개의 요소를 묶을 때 사용한다.
Wrapper | 하나의 요소를 묶을 때 사용한다.
Box | div태그를 사용할 때 권장한다.
List | ul, ol태그를 사용할 때 권장한다.
Item | li태그, 반복되는 요소를 사용할 때 권장한다.


<p><strong>타입 import</strong></p>
<p>타입 import할 때는 type only import를 한다.</p>
<pre><code class="language-jsx">import type { myType } from @types/myTypes
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>컴포넌트 export</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></p>
<p>컴포넌트를 export할 때는 default export를 사용한다.</p>
<pre><code class="language-jsx">const MyComponent = () =&gt; { ... }

export default MyComponent;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>함수, emotion 컴포넌트, 상수 export</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></p>
<p>함수, emotion 컴포넌트, 상수를 export할 때는 named export를 사용한다.</p>
<pre><code class="language-jsx">export const myFunction = () =&gt; { ... };

export const Container = styled.div``;
export const buttonStyle = css``;

export const MY_CONSTANT = {};
</code></pre>
<h3>5. 역할 분리</h3>
<p><strong><strong><strong><strong><strong>Hook</strong></strong></strong></strong></strong></p>
<p>View Component에서는 받아온 상태(데이터)를 그대로 받아온 표현하는 역할만 수행한다. 나머지 역할은 hook에서 한다.</p>
<h3>6. 주석</h3>
<p>주석을 달 때는 JSDoc을 사용한다.</p>
<pre><code class="language-jsx">/** 버튼 클릭 여부 */

/**
 * @param {string} name - 사용자의 이름 
 * @param {number} age - 사용자의 나이 
 *
 * @returns {Object} 사용자의 이름과 나이를 담은 객체를 반환 
 */
</code></pre>
<h3>7. 폴더구조</h3>
<pre><code class="language-jsx">📦src
┣ 📂assets
┃ ┣ 📂svg
┃ ┣ 📂png
┣ 📂api
┣ 📂components
┃ ┣ 📂common
┃ ┃ ┣ 📂Button
┃ ┃ ┃ ┣ 📜Button.tsx
┃ ┃ ┃ ┗ 📜Button.style.ts
┃ ┣ 📂layout
┃ ┃ ┣ 📂Header
┃ ┃ ┃ ┣ 📜Header.tsx
┃ ┃ ┃ ┗ 📜Header.style.ts
┃ ┃ ┣ 📂Flex
┃ ┃ ┃ ┣ 📜Flex.tsx
┃ ┃ ┃ ┗ 📜Flex.style.ts
┃ ┣ 📂product
┃ ┃ ┣ 📂ProductItem
┃ ┃ ┃ ┣ 📜ProductItem.tsx
┃ ┃ ┃ ┃ 📜ProductItem.stories.tsx
┃ ┃ ┣ 📂ProductList
┃ ┃ ┃ ┣ 📜ProductList.tsx
┃ ┃ ┃ ┗ 📜ProductList.stories.tsx
┣ 📂constants
┣ 📂mocks
┃ ┣ 📂handlers
┃ ┣ 📂data
┃ ┣ 📜browser.ts
┣ 📂store
┃ ┣ 📂product
┣ 📂stories
┃ ┣ 📂common
┃ ┃ ┣ 📜Button.stories.ts
┃ ┣ 📂product
┃ ┃ ┣ 📜ProductItem.stories.ts
┃ ┃ ┣ 📜ProductList.stories.ts
┣ 📂hooks
┃ ┣ 📂common
┃ ┃ ┣ 📜useModal.ts
┃ ┣ 📜useProduct.ts
┣ 📂pages
┃ ┣ 📜ProductListPage.ts
┣ 📂styles
┣ 📂types
┣ 📂utils
┣ 📂router
┃ ┣ 📜index.tsx
┣ 📜App.tsx
┣ 📜index.tsx
</code></pre>
