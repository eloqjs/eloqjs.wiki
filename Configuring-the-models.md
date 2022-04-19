> The documentation still in development and will be available soon on [https://eloqjs.com](https://eloqjs.com)

This is a basic guide to setting up your models.

```js
import { Model } from '@eloqjs/core'

class Post extends Model {
  static entity = 'posts'

  static fields () {
    return {
      title: String,
      body: {
        type: String,
        default: ''
      },
      published: {
        type: Boolean,
        default: false
      },
      publishedAt: {
        type: Date,
        cast: true,
        nullable: true
      },
      author: {
        type: User,
        relation: 'HasOne'
      }
    }
  }
}

class User extends Model {
  static entity = 'users'

  static fields () {
    return {
      name: String,
      email: String,
      posts: {
        type: Post,
        relation: 'HasMany'
      }
    }
  }
}
```

### Field Options

- `type`: The type of the field. You can pass an array to accept multiple types, e.g. `type: [String, Number]`.
  If the type is an `Object` or `Array` and you are using TypeScript, you can cast the type for better intellisense,
  e.g. `type: Object as FieldType<{ foo: 'bar' }>`. Works similar to vue props.
- `relation`: The relation type of the field. Can be `HasOne`, `HasMany`.
- `default`: The default value of the field. Must be a function if the type is not primitive.
- `nullable`: Whether the field is nullable. Set to `true` to use `null` instead of `undefined` as the default value.
- `cast`: Whether the field should be cast. Set to `true` to cast the field to the type defined in `type`.
  You can also explicitly set the type you want to cast to, e.g. `cast: Date`,
  or a function to define a custom type based on the value.
- `validate`: A validation function.
- `accessor`: A function to mutate the value when getting.
- `mutator`: A function to mutate the value when setting.
- `readOnly`: Whether the field should be included in payload when making requests.

## TypeScript

There are two ways to declare types. We can declare the types manually or use the type utils provided by ELOQJS to
automatically infer types based on `fields`. To have better intellisense for methods, use the automatic approach.

### Configuring automatic type inference

To infer the types automatically we must:

- Create an interface for the model that extends the `ModelProperties` util
- Use `ModelInput` util in the constructor
- Use `as const` in fields to ensure that the types are inferred correctly (due to TypeScript limitations)

```ts
import { Collection, Model, ModelOptions, ModelProperties, ModelInput } from '@eloqjs/core'

interface Post extends ModelProperties<typeof Post> {
  // `$modelType` is used to access the type of the model, so we have better intellisense.
  // We must set it manually here due to TypeScript limitations.
  $modelType: typeof Post
}

class Post extends Model {
  static entity = 'posts'

  constructor(data: ModelInput<typeof Post>, collection?: Collection<User>, options?: ModelOptions) {
    super(data, collection, options)
  }

  static fields() {
    return {
      title: String,
      body: {
        type: String,
        default: ''
      },
      published: {
        type: Boolean,
        default: false
      },
      publishedAt: {
        type: Date,
        cast: true,
        nullable: true
      },
      author: {
        type: User,
        relation: 'HasOne'
      }
    } as const // Don't forget the `as const`!
  }
}

interface User extends ModelProperties<typeof User> {
  // `$modelType` is used to access the type of the model, so we have better intellisense.
  // We must set it manually here due to TypeScript limitations.
  $modelType: typeof User
}

class User extends Model {
  static entity = 'users'

  constructor(data: ModelInput<typeof User>, collection?: Collection<User>, options?: ModelOptions) {
    super(data, collection, options)
  }

  static fields() {
    return {
      name: String,
      email: String,
      posts: {
        type: Post,
        relation: 'HasMany'
      }
    } as const // Don't forget the `as const`!
  }
}
```

### Setting the types manually

To infer the types manually we must:

- Declare the types in the model class
- Create an input interface for the model constructor

**What is the difference between the types declared in class and the ones in constructor?**

In the constructor we must accept a model class or a plain object for relations, e.g. `author?: User | UserInput`,
but the class instance must refer to the relation type, e.g. `author: HasOne<Model>`.
In addition, all properties are optional in the constructor.

```ts
import { Collection, Model, ModelOptions, HasOne, HasMany } from '@eloqjs/core'

interface PostInput {
  title?: string
  body?: string
  published?: boolean
  publishedAt?: Date | null
  author?: User | UserInput
}

class Post extends Model {
  title!: string | undefined
  body!: string
  published!: boolean
  publishedAt!: Date | null
  author!: HasOne<User>

  static entity = 'posts'

  constructor(data: PostInput, collection?: Collection<User>, options?: ModelOptions) {
    super(data, collection, options)
  }

  static fields() {
    return {
      title: String,
      body: {
        type: String,
        default: ''
      },
      published: {
        type: Boolean,
        default: false
      },
      publishedAt: {
        type: Date,
        cast: true,
        nullable: true
      },
      author: {
        type: User,
        relation: 'HasOne'
      }
    }
  }
}

interface UserInput {
  name?: string
  email?: string
  posts?: (Post | PostInput)[]
}

class User extends Model {
  name!: string | undefined
  email!: string | undefined
  posts!: HasMany<Post>

  static entity = 'users'

  constructor(data: UserInput, collection?: Collection<User>, options?: ModelOptions) {
    super(data, collection, options)
  }

  static fields() {
    return {
      name: String,
      email: String,
      posts: {
        type: Post,
        relation: 'HasMany'
      }
    }
  }
}
```
