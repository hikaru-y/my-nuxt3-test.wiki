Welcome to the my-nuxt3-test wiki!
```ts
export function useApi<T>(
  url: string,
  options?: MyOmit<NonNullable<Parameters<typeof useFetch<T>>[1]>, 'baseURL'>,
) {
  const res = useFetch<T>(url, {
    ...options,
  });
  return res;
}
```