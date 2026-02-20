# Sử dụng Nx để tạo workspace, app Angular, app React và libs

Mô tả ngắn: các lệnh mẫu dưới đây tạo một workspace trống rồi thêm project Angular, project React và một số thư viện (libs). Thực hiện trong terminal (Windows / macOS / Linux).

Yêu cầu: node, npm (hoặc pnpm/yarn), npx.

1) Tạo workspace trống
- Tạo workspace mới (empty preset):
```bash
npx create-nx-workspace@latest my-workspace --preset=empty --packageManager=npm
cd my-workspace
```

2) Cài plugin cần thiết (nếu cần)
- Cài các plugin Angular/React để đảm bảo generator có sẵn:
```bash
npm install -D @nrwl/angular @nrwl/react
# hoặc với pnpm
# pnpm add -D @nrwl/angular @nrwl/react
```

3) Tạo ứng dụng Angular
- Tạo app Angular (ví dụ có routing, scss):
```bash
npx nx g @nrwl/angular:application my-angular-app --routing --style=scss
# hoặc
nx g @nrwl/angular:application my-angular-app --routing --style=scss
```

4) Tạo ứng dụng React
- Tạo app React (ví dụ dùng TypeScript, css modules):
```bash
nx g @nrwl/react:application my-react-app --style=css --routing --bundler=webpack
```

5) Tạo thư viện (libs)
- Thư viện dùng chung (framework-agnostic):
```bash
nx g @nrwl/workspace:library shared-utils --directory=libs --publishable=false
```
- Thư viện UI cho Angular:
```bash
nx g @nrwl/angular:library ui-angular --style=scss
```
- Thư viện UI cho React:
```bash
nx g @nrwl/react:library ui-react --style=css
```
- Thư viện "command" bằng TypeScript (thư viện thuần logic, không UI):
    - Tùy chọn 1 — dùng generator js (thích hợp cho thư viện TypeScript/JS):
    ```bash
    nx g @nrwl/js:library command --directory=libs --bundler=tsc
    ```
    - Tùy chọn 2 — dùng workspace library (đơn giản, mặc định tạo TypeScript):
    ```bash
    nx g @nrwl/workspace:library command --directory=libs --publishable=false
    ```
    Gợi ý nội dung ban đầu (libs/command/src/index.ts):
    ```ts
    // Ví dụ hàm command đơn giản
    export async function runCommand(args: string[]): Promise<number> {
        console.log('Running command with args:', args);
        // logic xử lý ở đây
        return 0; // exit code
    }

    export type CommandResult = {
        code: number;
        message?: string;
    };
    ```

6) Một số lệnh hữu ích
- Chạy ứng dụng Angular:
```bash
nx serve my-angular-app
```
- Chạy ứng dụng React:
```bash
nx serve my-react-app
```
- Xây production:
```bash
nx build my-angular-app
nx build my-react-app
```
- Chạy tests:
```bash
nx test my-angular-app
nx test my-react-app
```
- Liệt kê project:
```bash
nx show projects
```

Gợi ý cấu trúc sau khi tạo:
- apps/
        - my-angular-app/
        - my-react-app/
- libs/
        - shared-utils/
        - ui-angular/
        - ui-react/
        - command/
- nx.json, workspace.json / project.json, package.json

Kết luận: thay tên project, thư viện và các flag (style, routing, directory, tags) theo nhu cầu. Nếu workspace ban đầu tạo với preset khác (ví dụ angular/react), một số bước cài plugin sẽ khác.
