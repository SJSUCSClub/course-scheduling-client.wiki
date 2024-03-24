# Creating a Component

Before creating a new component, it's important to understand the structure of the component. Make sure that the Figma file is up to date and that the component is well defined with all the necessary layouts, states, variants, and interactions.

## How to Create a New Component

1. **Create a New Folder (Optional)**: For components with distinct functionalities, create a new folder in the `components` directory to hold each sub-component. The folder name should be in kebab-case.

2. **Create a New Component File**: Create a new file in the new directory, or directly in the `components` directory. The file name should be in kebab-case.

   Example: `components/button.tsx`

3. **Define the Component**: Define a component using one of the following `components/button.tsx` templates.

   ```tsx
   const Button: React.FC<React.ButtonHTMLAttributes<HTMLButtonElement>> = (
     props,
   ) => <button {...props}>Button</button>;
   ```

   ```tsx
   interface ButtonProps {
     loading: boolean;
   }

   const Button: React.FC<ButtonProps> = ({ loading }) => (
     <button disabled={loading}>Button</button>
   );
   ```

   ```tsx
   interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
     loading: boolean;
   }

   // Note that the `props` are spread into the button element after the `onClick` handler. This is to ensure that the user can override the `onClick` handler if needed.
   const Button: React.FC<ButtonProps> = ({ loading, ...props }) => (
     <button disabled={loading} {...props}>
       Button
     </button>
   );
   ```

   Note: We pass the `props` to the component to allow the user to customize the component. If the component does not require any customization, you can remove the `props` parameter. If you are also passing custom props, consider making the component a client component by adding the `'use client'` directive at the top of the file and using the [`getCustomizableComponents()`](#how-to-use-getcustomizablecomponents)) utility to encapsulate custom props and container props separately.

   Example of `'use client'`:

   ```tsx
   'use client';

   import React from 'react';

   const Button: React.FC = () => {
     const [state, setState] = React.useState(false);
     const handleClick = () => setState(!state);
     return <button onClick={handleClick}>Button</button>;
   };
   ```

4. **Style the Component**: Style the component using Tailwind CSS. Prefer to utilize the custom classes in `tailwind.config.js` to ensure consistency across the application.

   ```ts
   // tailwind.config.js
   const config: Config = {
       theme: {
         colors: {
           primary: 'rgb(var(--color-primary))',
           secondary: 'rgb(var(--color-secondary))',
           accent: 'rgb(var(--color-accent))',
           background: 'rgb(var(--color-background))',
           text: 'rgb(var(--color-text))',
           neutral: 'rgb(var(--color-neutral))',
           important: 'rgb(var(--color-important))',
           highlight: 'rgb(var(--color-highlight))',
           good: 'rgb(var(--color-good))',
           ok: 'rgb(var(--color-ok))',
           bad: 'rgb(var(--color-bad))',
           border: 'rgb(var(--color-border)/ 0.5)',
           'hovered-border': 'rgb(var(--color-hovered-border)/ 0.5)',
       },
       // More configurations...
   }
   ```

   There are also some predefined utility classes that can be used like `max-width` and `default-border`.

   ```ts
   // tailwind.config.js
   const config: Config = {
     plugins: [
       plugin(({ addUtilities }) => {
         addUtilities({
           '.animation': {
             '@apply transition-all duration-100     ease-in-out': {},
           },
           '.max-width': {
             '@apply w-full max-w-[1076px]': {},
           },
           '.default-border': {
             '@apply border-2 border-border': {},
           },
           '.default-border-focus': {
             '@apply border-2 border-primary': {},
           },
         });
       }),
       // ...
     ],
     // More configurations...
   };
   ```

   Example:

   ```tsx
   // components/button.tsx
   const Button: React.FC = () => (
     <button className="bg-primary hover:bg-primary-700 default-border rounded px-4 py-2 font-bold text-white">
       Button
     </button>
   );
   ```

   Note: For media queries, prefer to use the `max-lg:` and `lg:` prefixes only to ensure that the styles are applied consistently across the application.

   If you want to apply a custom class to the component, [try this](https://tailwindcss.com/docs/adding-custom-styles#using-arbitrary-values).

   If you need to apply a different alpha value to an already defined color, you can find the CSS variable for the color you need in `global.css` and use it like this.

   ```tsx
   const Button: React.FC = () => (
     // rgb(var(--var-name)/ <alpha value>)
     <button className="bg-[rgb(var(--color-primary)/ 0.5)]">Button</button>
   );
   ```

   Use the `clsx` utility to conditionally apply or join classNames.

   ```tsx
   import clsx from 'clsx';

   interface ButtonProps {
     loading: boolean;
   }

   const Button: React.FC<ButtonProps> = ({ loading }) => (
     <button
       className={clsx(
         'bg-primary hover:bg-primary-700 default-border rounded px-4 py-2 font-bold text-white',
         { 'cursor-not-allowed opacity-50': loading },
       )}
     >
       Button
     </button>
   );
   ```

   Use [`tailwindcss-unimportant`](https://github.com/mwnciau/tailwindcss-unimportant) in conjunction with [`clsx`](https://github.com/lukeed/clsx) to create components with overridable styles.

   ```tsx
   import clsx from 'clsx';

   interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
     loading: boolean;
   }

   const Button: React.FC<ButtonProps> = ({ loading, ...props }) => (
     <button
       {...props}
       className={clsx(
         '-:bg-primary -:hover:bg-primary-700 -:default-border -:rounded -:px-4 -:py-2 -:font-bold -:text-white',
         { '-:cursor-not-allowed -:opacity-50': loading },
         props.className,
       )}
     >
       Button
     </button>
   );
   ```

   If the component requires dynamic styles, consider using inline styles. Tailwind CSS is compiled at build time, so it does not support [truly dynamic styles](https://v2.tailwindcss.com/docs/just-in-time-mode#:~:text=Arbitrary%20values%20cannot%20be%20computed%20from%20dynamic%20values).

   ```tsx
   interface ButtonProps {
     rating: number;
   }
   const Button: React.FC<ButtonProps> = ({ rating }) => (
     <button
       style={{
         // This pattern is used throughout the application to dynamically apply styles based on a value (i.e rating). The `getEvaluation` function returns either `'good'`, `'ok'`, or `'bad'` based on the input and type arguments.
         backgroundColor: `rgb(var(--color-${getEvaluation(
           rating,
           'rating',
         )}))`,
       }}
     >
       {rating}
     </button>
   );
   ```

5. **Export the Component**: Export the component to make it available for use in other files. Make the component the default export. If you need to export multiple components, consider exporting them as named exports.

   ```tsx
   export default Button;
   ```

## How to Use `getCustomizableComponents()`

1. **Define Custom Props**: Define a custom props interface for the component.

   ```tsx
   interface ButtonProps {
     loading: boolean;
   }
   ```

2. **Use `getCustomizableComponents()`**: Use the `getCustomizableComponents()` utility to encapsulate custom props and container props separately.

   ```tsx
   import getCustomizableComponents from '@/utils/get-customizable-components';

   const {
     Default: Button,
     Box: ButtonBox,
     BoxProvider: ButtonBoxProvider,
   } = getCustomizableComponents<
     ButtonProps,
     React.ButtonHTMLAttributes<HTMLButtonElement>
   >({
     box:
       ({ loading }) =>
       ({ children, ...props }) => (
         <button disabled={loading} {...props}>
           {children}
         </button>
       ),
   });
   ```

   Optionally, you can also define the `fallback` property to provide a default component if the `box` property is not defined, or the `Box` component is not wrapped in a `BoxProvider`. This is useful when you want to provide a default implementation for the component. These can be used to create loading skeletons or placeholders.

   ```tsx
   const {
     // ...
   } = getCustomizableComponents<
     // ...
   >({
     fallback: ({ children, ...props }) => (
       <button {...props}>{children}</button>
     ),
     // ...
   });
   ```

3. **Export the Components**: Export the components to make them available for use in other files. Make the `Default` component the default export.

   ```tsx
   export { ButtonBox, ButtonBoxProvider };
   export default Button;
   ```

4. **Use the Components**:

   Use the `Default` component as is...

   ```tsx
   import Button from '@/components/button';

   const App: React.FC = () => <Button loading={false}>Button</Button>;
   ```

   ...or wrap the `Box` component in a `BoxProvider` to provide customizable container props.

   ```tsx
   import { ButtonBoxProvider } from '@/components/button';

   const App: React.FC = () => (
     <ButtonBoxProvider loading={false}>
       <ButtonBox className="rounded-md" onClick={() => console.log('hello')}>
         Button
       </ButtonBox>
     </ButtonBoxProvider>
   );
   ```

## When to Use `getCustomizableComponents()`

In general, you should not use `getCustomizableComponents()` unless you have a good reason to do so. You might consider using `getCustomizableComponents()` when you need access to the container props of a component (i.e., `className`, `style`, `onClick`, etc.), but you've also defined custom props for it.

# Creating a New Page

Again, before creating a new page, make sure that the Figma file is up to date and that the page is well defined.

Refer to the Next.js documentation for more information on [creating new routes](https://nextjs.org/docs/app/building-your-application/routing).

# Creating a New Mock API Route

When building a new feature that relies on the backend API, you should have your expected API interface well defined. It's good to understand how your feature will utilize the data before before the backend team creates the endpoint. You can worry less about mangling around data post-development, and more about creating optimized interfaces.

1. **Define your routes expected Response, Params, and/or Body in the `types/api` directory**: See [Types](https://github.com/SJSUCSClub/course-scheduling-client/wiki/Types) for more information.

   ```ts
   // types/api/test.ts
   export interface TestRouteResponse extends PaginatedItems<string> {}
   export interface TestRouteParams {
     itemsPerPage: number;
     page: number;
   }
   export interface TestRouteBody {
     filters: string[];
   }
   ```

2. **Create your new route in the `app/mock-api` directory**: The route should follow kebab-case naming.

   Example: `app/mock-api/my-route/test.ts`

3. **Define your route handler**: The route handler is the `response` named export. It can be a function that takes in parameters and returns a response, or the response itself.:

   - ```ts
     (body: Body) => any;
     ```
   - ```ts
     (params: RequestParamsType<Params>) => any;
     ```
   - ```ts
     (params: RequestParamsType<Params>, body: Body) => any;
     ```
   - ```ts
     any;
     ```

   Examples:

   ```ts
   // app/mock-api/my-route/test.ts
   import { FakeResponseFunctionType } from '@/utils/fake-fetch';
   import getPaginatedItems from '@/utils/get-paginated-items';

   const items = ['item1', 'item2', 'item3'];

   export const response: FakeResponseFunctionType<
     TestRouteParams,
     TestRouteBody
   > = ({ itemsPerPage, page }, { filters }): TestRouteResponse =>
     getPaginatedItems<string>({
       items: items.filter((item) => filters.includes(item)),
       itemsPerPage,
       page,
     });
   ```

   ```ts
   // app/mock-api/my-route/test.ts
   import { FakeResponseFunctionType } from '@/utils/fake-fetch';
   import getPaginatedItems from '@/utils/get-paginated-items';

   const items = ['item1', 'item2', 'item3'];

   export const response: FakeResponseFunctionType<TestRouteParams> = ({
     itemsPerPage,
     page,
   }): TestRouteResponse =>
     getPaginatedItems<string>({
       items,
       itemsPerPage,
       page,
     });
   ```

   ```ts
   // app/mock-api/my-route/test.ts
   import { FakeResponseFunctionType } from '@/utils/fake-fetch';
   import getPaginatedItems from '@/utils/get-paginated-items';

   const items = ['item1', 'item2', 'item3'];

   export const response: FakeResponseFunctionType<undefined, TestRouteBody> = ({
     filters,
   }): TestRouteResponse =>
     getPaginatedItems<string>({
       items: items.filter((item) => filters.includes(item)),
       2,
       0,
     });
   ```

   ```ts
   // app/mock-api/my-route/test.ts
   import getPaginatedItems from '@/utils/get-paginated-items';

   const items = ['item1', 'item2', 'item3'];

   export const response: TestRouteResponse =
     getPaginatedItems<string>({
       items,
       2,
       0,
     });
   ```

4. **Use the route in your application**: Use the `fakeFetch` utility to fetch data from the mock API.

   ```tsx
   import {
     TestRouteParams,
     TestRouteResponse,
   } from '@/types/api/my-route/test';
   import fakeFetch from '@/utils/fake-fetch';

   export default async function Page({ params }: { params: { id: string } }) {
     const response = await fakeFetch<TestRouteResponse, TestRouteParams>({
       endpoint: '/my-route/test',
       params: { itemsPerPage: 4, page: 0 },
       timeout: 2000,
     });

     return (
       <>
         {response.items.map((item) => (
           <div key={item}>{item}</div>
         ))}
       </>
     );
   }
   ```

# Fetching Data

# Authorization

# Posting Data

# Providing Session Data (TODO)

For components that require session data, use the `SessionProvider` component to provide the session data to the component tree.

```tsx
'use client';

import Session from '@/components/session-wrapper.tsx';

const App: React.FC = () => (
  <Session>
    <div>App</div>
  </Session>
);
```