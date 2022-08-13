# Atom Data Type

- button
  ```tsx
  type ButtonType = {
    size?: string;
    color?: string;
  };

  Button.defaultProps = {
    size: "Small",
    color: "#ffcfcf",
  };
  ```
- chat
  ```tsx
  type ChatProps = { 
    from: string; 
    type: "Mine" | "Other"; 
    message: string; 
    src: string | null 
  };
  ```

- menuType
  ```tsx
  type menuType = {
    link?: string;
    name: string;
  };
  ```

- imageDiv
```tsx
  export type ImageDivType = {
    type: string;
    image: string;
  };
```

- LocationDropDown
  ```tsx
  type LocationDropDownProps = { 
    locSelected: string; 
    handleLocationSelected: (e: React.ChangeEvent<HTMLSelectElement>) => void; 
    id: string 
  };
  ```

- profileImage
```tsx
  type ProfileImageType = {
    image: string | ArrayBuffer | null;
    type: string;
    onClick?: React.MouseEventHandler;
    ref?: (el: any) => HTMLDivElement;
    children?: React.ReactNode;
  };
```
- profileInfo
```tsx
  type PersonInfoType = {
    [key: string]: string | number | undefined | null | PersonInfoType[];
    id: string;
    image: string | null;
    location: string;
    sex: string;
    age: number;
    info: string;
    gid?: number | null;
    idx?: number;
  };

  type ProfileType = PersonInfoType & {
    member?: PersonInfoType[];
  };
```

- RequestButton
```tsx
  type RequestType = {
    from: string;
    to: string;
    info: ProfileType;
    state: string;
  };

  type RequestButtonProps = { type: string; data: RequestType; isTeam: string };
```

- SideBarDiv
```tsx
  type SideBarDivProps = { menu: string; link: string };
```

---

# API Data Type

- cowDogState:ProfileType[]
```tsx
  type PersonInfoType = {
    [key: string]: string | number | undefined | null | PersonInfoType[];
    id: string;
    image: string | null;
    location: string;
    sex: string;
    age: number;
    info: string;
    gid?: number | null;
    idx?: number;
  };

  type ProfileType = PersonInfoType & {
    member?: PersonInfoType[];
  };
```

- chatTarget:ChatInfoType
```tsx
  type PersonInfoType = {
    [key: string]: string | number | undefined | null | PersonInfoType[];
    id: string;
    image: string | null;
    location: string;
    sex: string;
    age: number;
    info: string;
    gid?: number | null;
    idx?: number;
  };

  type MessageType = {
    from: string;
    message: string;
    source: string;
  };

  type ChatInfoType = {
    chatRoomId: number;
    member: PersonInfoType[];
    chatMessage: MessageType[];
  }
```

- joinChatRoomState:joinChatType
```tsx
  type joinChatType = {
    chatRoomId: number;
    notReadNum: number;
  };
```

- chatState:ChatInfoType
```tsx
  type PersonInfoType = {
    [key: string]: string | number | undefined | null | PersonInfoType[];
    id: string;
    image: string | null;
    location: string;
    sex: string;
    age: number;
    info: string;
    gid?: number | null;
    idx?: number;
  };

  type MessageType = {
    from: string;
    message: string;
    source: string;
  };

  type ChatInfoType = {
    chatRoomId: number;
    member: PersonInfoType[];
    chatMessage: MessageType[];
  }
```

- requestState : RequestType

```tsx
  type RequestType = {
    from: string;
    to: string;
    info: ProfileType;
    state: string;
  };
```

- teamState : TeamInfoType
```tsx
  type TeamInfoType = {
    image: string | null;
    id: string;
    info: string;
    location: string;
    age: number;
    sex: string;
    leader: string;
    member?: PersonInfoType[] | null;
  };
```

- userState: PersonInfoType
```tsx
  type PersonInfoType = {
    [key: string]: string | number | undefined | null | PersonInfoType[];
    id: string;
    image: string | null;
    location: string;
    sex: string;
    age: number;
    info: string;
    gid?: number | null;
    idx?: number;
  };
```