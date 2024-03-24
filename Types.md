# Adding an API Response/ Params/ Body Type

We define a Params type when we need to send simple data to the server. We can use an object with only `string | number | boolean | undefined | null` values. If the data is complex, we define a Body type.

Prefer to build these interface types using General Types in `types/general.ts` and Database Schema types in `types/database.ts`. Use the `Pick` Typescript utility to select only the necessary fields from the database schema types.

Note: The `database.ts` types are used only to define API interface types.

```ts
// types/api/reviews.ts
import { Course, Review, User } from '@/types/database';
import {
  GenericReviewType,
  PaginatedItems,
  SortType,
  TagType,
} from '@/types/general';

interface ProfessorReview
  extends GenericReviewType,
    Pick<
      Review,
      'id' | 'courseNumber' | 'department' | 'courseId' | 'professorId'
    > {}
export interface ProfessorReviewsRouteResponse
  extends PaginatedItems<ProfessorReview> {
  totalReviews: number;
  filters: {
    sort: SortType;
    tags: { tag: TagType; count: number }[];
    courses: { course: string; count: number }[];
  };
}
export interface ProfessorReviewsRouteParams
  extends Pick<PaginatedItems<ProfessorReview>, 'itemsPerPage' | 'page'>,
    Pick<User, 'id'> {}
export interface ProfessorReviewsRouteBody {
  filters?: {
    sort?: SortType;
    tags?: Review['tags'];
    courses?: Course['courseNumber' | 'department'][];
  };
}
```

# All Other Types

For all other types, we define them in the file where they are used. If a type is used in other places, but can be categorized into one file, we define it in that file. If a type is used in multiple places and can not be categorized into one file, we define it as a general type in `types/general.ts`.