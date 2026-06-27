 npm install
 npm install react-hook-form zod @hookform/resolvers
 gh repo create CRUDnextProduct --public --source=. remote=origin --push

npx shadcn@latest add field

npx shadcn@latest add  "@diceui/file-upload"

 https://github.com/Longfou1900/CRUD-next-PRoduct



 
PS D:\ISTAD\ITE3rd\Web\ITE_program\rtk-ite-gen3> git add .
warning: in the working copy of 'components.json', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'src/services/ecommerce.ts', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'src/components/ui/field.tsx', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'src/components/ui/file-upload.tsx', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'src/hooks/use-as-ref.ts', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'src/hooks/use-isomorphic-layout-effect.ts', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'src/hooks/use-lazy-ref.ts', LF will be replaced by CRLF the next time Git touches it
PS D:\ISTAD\ITE3rd\Web\ITE_program\rtk-ite-gen3> git init
Reinitialized existing Git repository in D:/ISTAD/ITE3rd/Web/ITE_program/rtk-ite-gen3/.git/
PS D:\ISTAD\ITE3rd\Web\ITE_program\rtk-ite-gen3> git commit -m "new now"
[main 020a581] new now
 22 files changed, 3068 insertions(+), 699 deletions(-)
 create mode 100644 src/components/example-form/UploadFile.tsx
 create mode 100644 src/components/example-form/form-exampleComponent.tsx
 create mode 100644 src/components/products/product-form/CreateProductForm.tsx
 create mode 100644 src/components/products/product-form/fields/DynamicField.tsx
 create mode 100644 src/components/products/product-form/form-fields-config.ts
 create mode 100644 src/components/products/product-form/product-form-schema.ts
 create mode 100644 src/components/ui/field.tsx
 create mode 100644 src/components/ui/file-upload.tsx
 create mode 100644 src/hooks/use-as-ref.ts
 create mode 100644 src/hooks/use-isomorphic-layout-effect.ts
 create mode 100644 src/hooks/use-lazy-ref.ts
 create mode 100644 src/services/ecommerce1.ts
 create mode 100644 src/services/uploadApi.ts
 PS D:\ISTAD\ITE3rd\Web\ITE_program\rtk-ite-gen3> git push
Enumerating objects: 57, done.
Counting objects: 100% (57/57), done.
Delta compression using up to 16 threads
Compressing objects: 100% (33/33), done.
Writing objects: 100% (36/36), 26.58 KiB | 2.04 MiB/s, done.
Total 36 (delta 8), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (8/8), completed with 8 local objects.
To https://github.com/Longfou1900/CRUD-next-PRoduct.git
   b9919aa..020a581  main -> main