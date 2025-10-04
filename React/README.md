# React Interview Questions

## Table of Contents
- [Beginner Level](#beginner-level)
- [Intermediate Level](#intermediate-level)
- [Advanced Level](#advanced-level)

---

## Beginner Level

### React Basics

1. What is React?
2. Who created React?
3. What are the main features of React?
4. What is JSX?
5. What is the difference between React and React DOM?
6. What is a component in React?
7. What are the types of components in React?
8. What is a functional component?
9. What is a class component?
10. What is the difference between functional and class components?
11. What is props?
12. What is state?
13. What is the difference between props and state?
14. What is the virtual DOM?
15. What is the difference between virtual DOM and real DOM?
16. What are the advantages of using React?
17. What are the limitations of React?
18. What is create-react-app?
19. How do you create a React app?
20. What is the folder structure of a React app?
21. What is package.json?
22. What is node_modules?
23. What is the public folder?
24. What is the src folder?
25. What is index.html?
26. What is index.js?
27. What is App.js?
28. What is ReactDOM.render()?
29. What is the root element?
30. What is React.StrictMode?
31. What is the purpose of StrictMode?
32. What are React fragments?
33. What is the shorthand syntax for fragments?
34. Why do we need fragments?
35. What is the key prop?
36. Why is the key prop important?
37. What are children props?
38. What is props.children?
39. What is prop drilling?
40. What are default props?

### JSX

41. What is the syntax of JSX?
42. Can browsers read JSX?
43. What is Babel?
44. What is the role of Babel in React?
45. What are expressions in JSX?
46. How do you embed expressions in JSX?
47. Can you use if statements in JSX?
48. How do you write conditional rendering in JSX?
49. What is the ternary operator in JSX?
50. What is the && operator in JSX?
51. How do you render lists in JSX?
52. What is the map() function in JSX?
53. How do you add comments in JSX?
54. What is className in JSX?
55. Why do we use className instead of class?
56. What is htmlFor in JSX?
57. Why do we use htmlFor instead of for?
58. What is camelCase in JSX?
59. What are inline styles in JSX?
60. How do you write inline styles?
61. What is the style object?
62. Can you use quotes in JSX attributes?
63. What are self-closing tags in JSX?
64. What are the rules of JSX?
65. Can you return multiple elements from a component?
66. What is adjacent JSX elements error?
67. How do you fix adjacent JSX elements error?
68. What is JavaScript XML?
69. What is React.createElement()?
70. What is the relationship between JSX and React.createElement()?

### Components

71. What is component composition?
72. What is component reusability?
73. How do you pass data to a component?
74. How do you receive props in a functional component?
75. How do you receive props in a class component?
76. What is destructuring props?
77. What is the props object?
78. Are props mutable or immutable?
79. Can you modify props?
80. What happens if you try to modify props?
81. What is state in React?
82. How do you initialize state in a class component?
83. How do you initialize state in a functional component?
84. What is the useState hook?
85. How do you update state?
86. What is setState()?
87. Is setState() synchronous or asynchronous?
88. Why is setState() asynchronous?
89. How do you access the previous state?
90. What is the functional form of setState()?
91. Can you call setState() in render?
92. What happens if you call setState() in render?
93. What is the second argument of setState()?
94. What is a callback in setState()?
95. What is state batching?
96. What is event handling in React?
97. How do you handle events in React?
98. What is the naming convention for event handlers?
99. What is SyntheticEvent?
100. What is event pooling?

### Props & State

101. What is one-way data flow?
102. What is unidirectional data flow?
103. What is parent component?
104. What is child component?
105. How do you pass data from parent to child?
106. How do you pass data from child to parent?
107. What is lifting state up?
108. When should you lift state up?
109. What is controlled component?
110. What is uncontrolled component?
111. What is the difference between controlled and uncontrolled components?
112. When should you use controlled components?
113. When should you use uncontrolled components?
114. What is a ref?
115. What is useRef hook?
116. What is React.createRef()?
117. How do you access DOM elements?
118. What is the ref attribute?
119. What is the difference between useRef and createRef?
120. What is forwarding refs?
121. What is React.forwardRef()?
122. Why do we need to forward refs?
123. What is form handling in React?
124. How do you handle input changes?
125. What is the onChange event?
126. What is the value attribute?
127. How do you handle form submission?
128. What is the onSubmit event?
129. How do you prevent default form submission?
130. What is event.preventDefault()?

### Lifecycle Methods

131. What are lifecycle methods?
132. What are the phases of component lifecycle?
133. What is the mounting phase?
134. What is the updating phase?
135. What is the unmounting phase?
136. What is componentDidMount()?
137. What is componentDidUpdate()?
138. What is componentWillUnmount()?
139. What is the constructor()?
140. What is render()?
141. What is shouldComponentUpdate()?
142. What is getSnapshotBeforeUpdate()?
143. What is componentDidCatch()?
144. What is getDerivedStateFromProps()?
145. What is getDerivedStateFromError()?
146. What are deprecated lifecycle methods?
147. What is componentWillMount()?
148. What is componentWillReceiveProps()?
149. What is componentWillUpdate()?
150. Why were these methods deprecated?

### Hooks Basics

151. What are React Hooks?
152. Why were hooks introduced?
153. What are the rules of hooks?
154. What is the useState hook?
155. How do you use useState?
156. What does useState return?
157. What is the useEffect hook?
158. What is the purpose of useEffect?
159. When does useEffect run?
160. What is the dependency array?
161. What is the cleanup function?
162. What is useContext hook?
163. What is useReducer hook?
164. What is useCallback hook?
165. What is useMemo hook?
166. What is useRef hook?
167. What is useImperativeHandle hook?
168. What is useLayoutEffect hook?
169. What is useDebugValue hook?
170. Can you use hooks in class components?
171. Can you call hooks conditionally?
172. Can you call hooks in loops?
173. Can you call hooks in nested functions?
174. What is the order of hook calls?
175. Why is hook order important?
176. What is custom hook?
177. How do you create a custom hook?
178. What is the naming convention for custom hooks?
179. Can custom hooks use other hooks?
180. What are the benefits of custom hooks?

### Lists & Keys

181. How do you render lists in React?
182. What is the map() method?
183. Why do we need keys in lists?
184. What is a key prop?
185. What happens if you don't provide keys?
186. Can you use index as key?
187. When is it acceptable to use index as key?
188. What are the problems with using index as key?
189. What makes a good key?
190. Should keys be globally unique?
191. Should keys be unique among siblings?
192. Can keys change between renders?
193. What happens if keys change?
194. Can you use random values as keys?
195. What is key reconciliation?
196. How does React use keys?
197. What is list optimization?
198. What is virtual DOM diffing?
199. What is reconciliation algorithm?
200. What is the importance of stable keys?

### Conditional Rendering

201. What is conditional rendering?
202. How do you conditionally render components?
203. What is if-else in conditional rendering?
204. What is ternary operator in conditional rendering?
205. What is && operator in conditional rendering?
206. What is short-circuit evaluation?
207. What is the nullish coalescing operator in rendering?
208. What is switch statement in rendering?
209. What is immediately invoked function expression (IIFE) in JSX?
210. What is element variable?
211. What is inline if with logical && operator?
212. What is inline if-else with conditional operator?
213. What is preventing component from rendering?
214. What is returning null from render?
215. What happens when you return null?
216. What is conditional prop passing?
217. What is spread operator for conditional props?
218. What is conditional styling?
219. What is classNames library?
220. What is conditional event handling?

---

## Intermediate Level

### Advanced Hooks

221. What is the useEffect dependency array in detail?
222. What happens with empty dependency array?
223. What happens with no dependency array?
224. What is the difference between componentDidMount and useEffect?
225. How do you replicate componentDidMount with useEffect?
226. How do you replicate componentDidUpdate with useEffect?
227. How do you replicate componentWillUnmount with useEffect?
228. What is the cleanup function in useEffect?
229. When does cleanup function run?
230. What is useLayoutEffect?
231. What is the difference between useEffect and useLayoutEffect?
232. When should you use useLayoutEffect?
233. What is useReducer?
234. When should you use useReducer instead of useState?
235. What is the reducer function?
236. What is the dispatch function?
237. What is the action object?
238. What is the state in useReducer?
239. What is the init function in useReducer?
240. What is lazy initialization in useReducer?
241. What is useCallback?
242. What is the purpose of useCallback?
243. When should you use useCallback?
244. What is referential equality?
245. What is useMemo?
246. What is the purpose of useMemo?
247. What is the difference between useCallback and useMemo?
248. What is expensive computation?
249. What is memoization?
250. When should you use useMemo?

### Context API

251. What is Context API?
252. What is React.createContext()?
253. What is Context.Provider?
254. What is Context.Consumer?
255. What is useContext hook?
256. What is the default value in createContext?
257. How do you update context value?
258. What is context provider?
259. What is context consumer?
260. What are the problems solved by Context API?
261. What is prop drilling problem?
262. How does Context API solve prop drilling?
263. What is multiple context?
264. How do you use multiple contexts?
265. What is context composition?
266. What is nested context?
267. What is context value optimization?
268. What is context re-rendering issue?
269. How do you optimize context performance?
270. What is context splitting?
271. What are the limitations of Context API?
272. When should you use Context vs Redux?
273. What is the Provider pattern?
274. What is the Consumer pattern?
275. What is context type in class components?
276. What is static contextType?
277. What is displayName in context?
278. What is default context value?
279. What is updating context from nested component?
280. What is consuming multiple contexts?

### Component Patterns

281. What are React component patterns?
282. What is component composition?
283. What is container component?
284. What is presentational component?
285. What is the difference between container and presentational components?
286. What is Higher-Order Component (HOC)?
287. How do you create a HOC?
288. What are the use cases for HOC?
289. What are the conventions for HOC?
290. What are the problems with HOC?
291. What is render props pattern?
292. What is a render prop?
293. How do you use render props?
294. What are the benefits of render props?
295. What is compound components pattern?
296. What is provider pattern?
297. What is controlled component pattern?
298. What is uncontrolled component pattern?
299. What is state reducer pattern?
300. What is props getter pattern?
301. What is custom hooks pattern?
302. What is React.Children API?
303. What is React.Children.map()?
304. What is React.Children.forEach()?
305. What is React.Children.count()?
306. What is React.Children.only()?
307. What is React.Children.toArray()?
308. What is React.cloneElement()?
309. What is props.children manipulation?
310. What is dynamic component selection?

### State Management

311. What is state management?
312. What is local state?
313. What is global state?
314. What is shared state?
315. What is derived state?
316. What is server state?
317. What is UI state?
318. What is the difference between local and global state?
319. When should you lift state up?
320. When should you keep state local?
321. What is Redux?
322. What is the Redux architecture?
323. What is a Redux store?
324. What is an action?
325. What is an action creator?
326. What is a reducer?
327. What is the dispatch function in Redux?
328. What is middleware in Redux?
329. What is Redux Thunk?
330. What is Redux Saga?
331. What is the difference between Redux Thunk and Redux Saga?
332. What is Redux Toolkit?
333. What is createSlice?
334. What is configureStore?
335. What is createAsyncThunk?
336. What is MobX?
337. What is Zustand?
338. What is Recoil?
339. What is Jotai?
340. What is Valtio?

### Performance Optimization

341. What is React performance optimization?
342. What is React.memo()?
343. What is the purpose of React.memo()?
344. What is shallow comparison?
345. What is deep comparison?
346. When should you use React.memo()?
347. What is PureComponent?
348. What is the difference between Component and PureComponent?
349. What is shouldComponentUpdate()?
350. How do you implement shouldComponentUpdate()?
351. What is lazy loading?
352. What is React.lazy()?
353. What is code splitting?
354. What is Suspense?
355. How do you use React.lazy() with Suspense?
356. What is dynamic import?
357. What is route-based code splitting?
358. What is component-based code splitting?
359. What is bundle size optimization?
360. What is tree shaking?
361. What is virtualization?
362. What is windowing?
363. What is react-window?
364. What is react-virtualized?
365. What is the difference between react-window and react-virtualized?
366. What is debouncing?
367. What is throttling?
368. What is useCallback for optimization?
369. What is useMemo for optimization?
370. What is key prop optimization?
371. What is avoiding inline functions?
372. What is avoiding inline objects?
373. What is production build?
374. What is the difference between development and production builds?
375. What is React DevTools Profiler?
376. What is profiling components?
377. What is flame graph?
378. What is ranked chart?
379. What is component render time?
380. What is commit phase?

### Forms & Validation

381. What is form handling in React?
382. What is controlled form?
383. What is uncontrolled form?
384. What is form library?
385. What is Formik?
386. What is React Hook Form?
387. What is the difference between Formik and React Hook Form?
388. What is form validation?
389. What is client-side validation?
390. What is server-side validation?
391. What is validation schema?
392. What is Yup?
393. What is Zod?
394. What is form state management?
395. What is field-level validation?
396. What is form-level validation?
397. What is async validation?
398. What is touched field?
399. What is dirty field?
400. What is pristine form?
401. What is form submission?
402. What is preventing form submission?
403. What is form reset?
404. What is initial values?
405. What is field array?
406. What is dynamic form fields?
407. What is file upload in forms?
408. What is multi-step form?
409. What is form wizard?
410. What is conditional fields?

### Routing

411. What is routing in React?
412. What is React Router?
413. What is BrowserRouter?
414. What is HashRouter?
415. What is the difference between BrowserRouter and HashRouter?
416. What is Routes?
417. What is Route?
418. What is Link?
419. What is NavLink?
420. What is Navigate?
421. What is the difference between Link and NavLink?
422. What is URL parameters?
423. What is useParams hook?
424. What is query parameters?
425. What is useSearchParams hook?
426. What is useNavigate hook?
427. What is useLocation hook?
428. What is programmatic navigation?
429. What is nested routing?
430. What is Outlet?
431. What is index route?
432. What is layout route?
433. What is protected route?
434. What is route guards?
435. What is lazy loading routes?
436. What is 404 page?
437. What is catch-all route?
438. What is redirect?
439. What is replace in navigation?
440. What is browser history?

### API Integration

441. What is API call in React?
442. What is fetch API?
443. What is axios?
444. What is the difference between fetch and axios?
445. Where should you make API calls?
446. What is useEffect for API calls?
447. What is loading state?
448. What is error state?
449. What is data state?
450. What is try-catch for error handling?
451. What is async/await in React?
452. What is Promise in React?
453. What is API error handling?
454. What is retry logic?
455. What is request cancellation?
456. What is AbortController?
457. What is request timeout?
458. What is API authentication?
459. What is token management?
460. What is API interceptors?
461. What is base URL configuration?
462. What is environment variables?
463. What is .env file?
464. What is process.env?
465. What is REACT_APP_ prefix?
466. What is API caching?
467. What is SWR?
468. What is React Query?
469. What is data fetching library?
470. What is stale-while-revalidate?

### Testing

471. What is testing in React?
472. What is unit testing?
473. What is integration testing?
474. What is end-to-end testing?
475. What is Jest?
476. What is React Testing Library?
477. What is Enzyme?
478. What is the difference between React Testing Library and Enzyme?
479. What is test runner?
480. What is test suite?
481. What is test case?
482. What is assertion?
483. What is expect()?
484. What is toBe()?
485. What is toEqual()?
486. What is render() in testing?
487. What is screen?
488. What is getBy queries?
489. What is queryBy queries?
490. What is findBy queries?
491. What is the difference between getBy, queryBy, and findBy?
492. What is fireEvent?
493. What is userEvent?
494. What is the difference between fireEvent and userEvent?
495. What is waitFor?
496. What is mock function?
497. What is jest.fn()?
498. What is jest.mock()?
499. What is snapshot testing?
500. What is test coverage?

---

## Advanced Level

### Advanced Patterns

501. What is compound components pattern in detail?
502. What is state colocation?
503. What is prop collections pattern?
504. What is state initializer pattern?
505. What is state reducer pattern in detail?
506. What is control props pattern?
507. What is custom hook pattern?
508. What is Provider pattern in detail?
509. What is HOC composition?
510. What is render props vs HOC?
511. What is hooks vs render props?
512. What is inversion of control?
513. What is dependency injection in React?
514. What is component injection?
515. What is slot pattern?
516. What is portal pattern?
517. What is modal pattern?
518. What is tooltip pattern?
519. What is dropdown pattern?
520. What is accordion pattern?
521. What is tabs pattern?
522. What is carousel pattern?
523. What is infinite scroll pattern?
524. What is pagination pattern?
525. What is search pattern?
526. What is filter pattern?
527. What is sort pattern?
528. What is breadcrumb pattern?
529. What is stepper pattern?
530. What is wizard pattern?

### Advanced Hooks

531. What is useId hook?
532. What is useSyncExternalStore hook?
533. What is useTransition hook?
534. What is useDeferredValue hook?
535. What is useInsertionEffect hook?
536. What is concurrent features?
537. What is startTransition?
538. What is isPending?
539. What is the difference between useTransition and useDeferredValue?
540. What is Suspense for data fetching?
541. What is Error Boundary?
542. What is componentDidCatch() in detail?
543. What is getDerivedStateFromError()?
544. What is error boundary limitations?
545. What is React.lazy() in detail?
546. What is named exports with lazy?
547. What is preloading with lazy?
548. What is retry with lazy?
549. What is custom useAsync hook?
550. What is custom useLocalStorage hook?
551. What is custom useDebounce hook?
552. What is custom useThrottle hook?
553. What is custom usePrevious hook?
554. What is custom useToggle hook?
555. What is custom useOnClickOutside hook?
556. What is custom useKeyPress hook?
557. What is custom useEventListener hook?
558. What is custom useWindowSize hook?
559. What is custom useIntersectionObserver hook?
560. What is custom useFetch hook?

### React 18 Features

561. What is React 18?
562. What are the new features in React 18?
563. What is automatic batching?
564. What is batching in React?
565. What is flushSync?
566. What is createRoot?
567. What is hydrateRoot?
568. What is the difference between createRoot and render?
569. What is Suspense in React 18?
570. What is Concurrent Mode?
571. What is Concurrent Rendering?
572. What is the difference between Concurrent Mode and Concurrent Features?
573. What is startTransition?
574. What is useTransition?
575. What is useDeferredValue?
576. What is the difference between startTransition and setTimeout?
577. What is Suspense for SSR?
578. What is selective hydration?
579. What is streaming SSR?
580. What is React Server Components?
581. What is Server Components?
582. What is Client Components?
583. What is the difference between Server and Client Components?
584. What is use server directive?
585. What is use client directive?
586. What is new Suspense architecture?
587. What is useId?
588. What is useSyncExternalStore?
589. What is useInsertionEffect?
590. What is automatic batching in event handlers?

### Performance Deep Dive

591. What is React Fiber?
592. What is Fiber architecture?
593. What is reconciliation algorithm in detail?
594. What is diffing algorithm?
595. What is heuristic algorithm?
596. What is tree diffing?
597. What is component diffing?
598. What is element diffing?
599. What is key-based reconciliation?
600. What is time slicing?
601. What is priority-based rendering?
602. What is interruptible rendering?
603. What is resumable rendering?
604. What is work-in-progress tree?
605. What is current tree?
606. What is double buffering?
607. What is commit phase in detail?
608. What is render phase in detail?
609. What is passive effects?
610. What is layout effects?
611. What is synchronous rendering?
612. What is asynchronous rendering?
613. What is concurrent rendering in detail?
614. What is lane model?
615. What is scheduler?
616. What is priority levels?
617. What is expiration time?
618. What is work loop?
619. What is unit of work?
620. What is fiber node?

### Server-Side Rendering

621. What is Server-Side Rendering (SSR)?
622. What is Client-Side Rendering (CSR)?
623. What is the difference between SSR and CSR?
624. What are the benefits of SSR?
625. What are the challenges of SSR?
626. What is ReactDOMServer?
627. What is renderToString?
628. What is renderToStaticMarkup?
629. What is the difference between renderToString and renderToStaticMarkup?
630. What is hydration?
631. What is ReactDOM.hydrate?
632. What is hydrateRoot in React 18?
633. What is the difference between render and hydrate?
634. What is isomorphic/universal JavaScript?
635. What is data fetching in SSR?
636. What is getServerSideProps in Next.js?
637. What is getStaticProps in Next.js?
638. What is getInitialProps?
639. What is SSR caching?
640. What is streaming SSR?
641. What is renderToPipeableStream?
642. What is renderToReadableStream?
643. What is selective hydration?
644. What is progressive hydration?
645. What is partial hydration?
646. What is islands architecture?
647. What is React Server Components vs SSR?
648. What is SSG (Static Site Generation)?
649. What is ISR (Incremental Static Regeneration)?
650. What is the difference between SSR, SSG, and ISR?

### TypeScript with React

651. What is TypeScript in React?
652. What are the benefits of TypeScript in React?
653. What is React.FC?
654. What is React.FunctionComponent?
655. What is React.Component type?
656. What is props typing?
657. What is state typing?
658. What is event typing?
659. What is React.MouseEvent?
660. What is React.ChangeEvent?
661. What is React.FormEvent?
662. What is React.KeyboardEvent?
663. What is children typing?
664. What is React.ReactNode?
665. What is React.ReactElement?
666. What is React.JSX.Element?
667. What is the difference between ReactNode, ReactElement, and JSX.Element?
668. What is ref typing?
669. What is React.RefObject?
670. What is React.MutableRefObject?
671. What is generic components?
672. What is component props interface?
673. What is extending component props?
674. What is HTMLAttributes?
675. What is ComponentProps?
676. What is custom hook typing?
677. What is context typing?
678. What is reducer typing?
679. What is action typing?
680. What is discriminated unions in reducers?

### Advanced State Management

681. What is Redux Toolkit in detail?
682. What is RTK Query?
683. What is createApi?
684. What is endpoints in RTK Query?
685. What is query vs mutation?
686. What is cache management in RTK Query?
687. What is optimistic updates?
688. What is pessimistic updates?
689. What is normalized state?
690. What is denormalized state?
691. What is entity adapter?
692. What is createEntityAdapter?
693. What is Redux middleware in detail?
694. What is Redux DevTools?
695. What is time-travel debugging?
696. What is Redux Persist?
697. What is Immer in Redux Toolkit?
698. What is immutable updates?
699. What is mutable updates with Immer?
700. What is Redux Saga effects?
701. What is take effect?
702. What is put effect?
703. What is call effect?
704. What is fork effect?
705. What is select effect?
706. What is Redux Observable?
707. What is Recoil atoms?
708. What is Recoil selectors?
709. What is atom family?
710. What is selector family?

### Testing Advanced

711. What is test-driven development (TDD)?
712. What is behavior-driven development (BDD)?
713. What is mocking in React?
714. What is mocking modules?
715. What is mocking API calls?
716. What is mocking timers?
717. What is jest.useFakeTimers?
718. What is jest.advanceTimersByTime?
719. What is testing async code?
720. What is waitFor in testing?
721. What is waitForElementToBeRemoved?
722. What is testing custom hooks?
723. What is renderHook?
724. What is act() in testing?
725. What is testing context?
726. What is wrapper in testing?
727. What is testing Redux?
728. What is testing router?
729. What is MemoryRouter?
730. What is testing forms?
731. What is testing validation?
732. What is testing API integration?
733. What is MSW (Mock Service Worker)?
734. What is testing error boundaries?
735. What is testing Suspense?
736. What is testing lazy components?
737. What is E2E testing?
738. What is Cypress?
739. What is Playwright?
740. What is visual regression testing?

### Build & Deployment

741. What is webpack?
742. What is webpack configuration?
743. What is webpack loader?
744. What is webpack plugin?
745. What is babel-loader?
746. What is css-loader?
747. What is style-loader?
748. What is file-loader?
749. What is url-loader?
750. What is HtmlWebpackPlugin?
751. What is MiniCssExtractPlugin?
752. What is TerserPlugin?
753. What is webpack-dev-server?
754. What is hot module replacement?
755. What is Vite?
756. What is the difference between webpack and Vite?
757. What is build optimization?
758. What is bundle analysis?
759. What is webpack-bundle-analyzer?
760. What is source maps?
761. What is environment variables in build?
762. What is production build optimization?
763. What is static asset optimization?
764. What is CDN integration?
765. What is deployment strategies?
766. What is CI/CD?
767. What is Vercel?
768. What is Netlify?
769. What is Docker for React?
770. What is nginx configuration?

### Next.js & Meta Frameworks

771. What is Next.js?
772. What is file-based routing?
773. What is pages directory?
774. What is app directory?
775. What is the difference between pages and app directory?
776. What is dynamic routing in Next.js?
777. What is catch-all routes?
778. What is API routes?
779. What is middleware in Next.js?
780. What is Image component?
781. What is next/image optimization?
782. What is Link component in Next.js?
783. What is Head component?
784. What is Script component?
785. What is getStaticProps?
786. What is getStaticPaths?
787. What is getServerSideProps?
788. What is ISR (Incremental Static Regeneration)?
789. What is revalidate?
790. What is on-demand revalidation?
791. What is Server Components in Next.js?
792. What is Client Components in Next.js?
793. What is Server Actions?
794. What is use server directive?
795. What is use client directive?
796. What is streaming in Next.js?
797. What is loading.js?
798. What is error.js?
799. What is not-found.js?
800. What is layout.js?

### Security

801. What is XSS (Cross-Site Scripting)?
802. How does React prevent XSS?
803. What is dangerouslySetInnerHTML?
804. Why is dangerouslySetInnerHTML dangerous?
805. What is sanitization?
806. What is DOMPurify?
807. What is CSRF (Cross-Site Request Forgery)?
808. How do you prevent CSRF in React?
809. What is authentication in React?
810. What is authorization in React?
811. What is JWT authentication?
812. What is OAuth in React?
813. What is token storage?
814. What is secure cookie?
815. What is HttpOnly cookie?
816. What is localStorage security?
817. What is sessionStorage security?
818. What is HTTPS?
819. What is Content Security Policy?
820. What is dependency vulnerabilities?
821. What is npm audit?
822. What is package-lock.json?
823. What is secure dependencies?
824. What is input validation?
825. What is output encoding?
826. What is API security?
827. What is CORS?
828. What is rate limiting?
829. What is protected routes?
830. What is role-based access control?

### Accessibility

831. What is accessibility (a11y)?
832. What is ARIA?
833. What is semantic HTML?
834. What is alt text?
835. What is keyboard navigation?
836. What is focus management?
837. What is focus trap?
838. What is skip links?
839. What is ARIA roles?
840. What is aria-label?
841. What is aria-labelledby?
842. What is aria-describedby?
843. What is aria-hidden?
844. What is aria-live?
845. What is screen readers?
846. What is color contrast?
847. What is WCAG?
848. What is WCAG levels?
849. What is accessible forms?
850. What is accessible modals?
851. What is accessible dropdowns?
852. What is accessible tooltips?
853. What is accessible tabs?
854. What is accessible tables?
855. What is eslint-plugin-jsx-a11y?
856. What is React accessibility testing?
857. What is axe-core?
858. What is Lighthouse accessibility audit?
859. What is keyboard-only navigation?
860. What is focus indicators?

### Advanced TypeScript

861. What is generic props?
862. What is conditional types in React?
863. What is utility types in React?
864. What is Omit utility type?
865. What is Pick utility type?
866. What is Partial utility type?
867. What is Required utility type?
868. What is Record utility type?
869. What is Readonly utility type?
870. What is ReturnType utility type?
871. What is Parameters utility type?
872. What is ComponentPropsWithRef?
873. What is ComponentPropsWithoutRef?
874. What is ElementType?
875. What is forwardRef with TypeScript?
876. What is generic forwardRef?
877. What is HOC typing?
878. What is render props typing?
879. What is children as a function?
880. What is polymorphic components?
881. What is as prop pattern?
882. What is type narrowing in React?
883. What is type guards in React?
884. What is exhaustive checking?
885. What is branded types?
886. What is nominal typing?
887. What is structural typing?
888. What is type inference in hooks?
889. What is const assertions?
890. What is template literal types in React?

### Micro-Frontends

891. What are micro-frontends?
892. What is Module Federation?
893. What is Webpack Module Federation?
894. What is single-spa?
895. What is shared dependencies?
896. What is remote module?
897. What is host application?
898. What is runtime integration?
899. What is build-time integration?
900. What is iframe integration?
901. What is Web Components integration?
902. What is communication between micro-frontends?
903. What is shared state in micro-frontends?
904. What is routing in micro-frontends?
905. What is styling in micro-frontends?
906. What is versioning in micro-frontends?
907. What is independent deployment?
908. What is incremental upgrades?
909. What is team autonomy?
910. What are the challenges of micro-frontends?

### Animation

911. What is animation in React?
912. What is CSS animations in React?
913. What is React Transition Group?
914. What is Framer Motion?
915. What is React Spring?
916. What is GSAP with React?
917. What is Lottie animations?
918. What is transition component?
919. What is CSSTransition?
920. What is TransitionGroup?
921. What is enter/exit animations?
922. What is mounting/unmounting animations?
923. What is list animations?
924. What is page transitions?
925. What is route transitions?
926. What is gesture animations?
927. What is drag animations?
928. What is scroll animations?
929. What is parallax effect?
930. What is performance of animations?

### Internationalization

931. What is internationalization (i18n)?
932. What is localization (l10n)?
933. What is react-i18next?
934. What is react-intl?
935. What is translation files?
936. What is locale detection?
937. What is language switching?
938. What is RTL (Right-to-Left) support?
939. What is date formatting?
940. What is number formatting?
941. What is currency formatting?
942. What is plural forms?
943. What is interpolation?
944. What is context in translations?
945. What is namespace in translations?
946. What is lazy loading translations?
947. What is translation management?
948. What is missing translations?
949. What is fallback language?
950. What is locale persistence?

### Best Practices

951. What are React best practices?
952. What is component organization?
953. What is folder structure?
954. What is file naming conventions?
955. What is component naming conventions?
956. What is prop naming conventions?
957. What is event handler naming?
958. What is state naming?
959. What is import organization?
960. What is code splitting best practices?
961. What is lazy loading best practices?
962. What is error handling best practices?
963. What is logging best practices?
964. What is documentation?
965. What is PropTypes?
966. What is TypeScript vs PropTypes?
967. What is code review checklist?
968. What is performance checklist?
969. What is security checklist?
970. What is accessibility checklist?

### Future & Ecosystem

971. What is React 19?
972. What are React Server Components?
973. What is React Compiler?
974. What is React Forget?
975. What is React Native?
976. What is React Native Web?
977. What is Expo?
978. What is Gatsby?
979. What is Remix?
980. What is Astro?
981. What is Preact?
982. What is Solid.js?
983. What is Svelte?
984. What is Vue comparison?
985. What is Angular comparison?
986. What is the future of React?
987. What is concurrent features future?
988. What is streaming future?
989. What is edge computing?
990. What is React ecosystem?
991. What is React community?
992. What is React RFC process?
993. What is React working group?
994. What is React documentation?
995. What is React beta docs?
996. What is learning React?
997. What are React resources?
998. What are React conferences?
999. What are React podcasts?
1000. What is staying updated with React?

---

## Total Questions: 1000

This comprehensive guide covers React from basic fundamentals to advanced concepts including hooks, performance, patterns, testing, TypeScript, Next.js, and modern React features.
