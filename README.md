## Next.js App Router Course - Starter

This is the starter template for the Next.js App Router Course. It contains the starting code for the dashboard application.

For more information, see the [course curriculum](https://nextjs.org/learn) on the Next.js Website.


## Next Image
- Tránh làm vỡ layout khi ảnh đang load
- Resizing ảnh ở những thiết bị khác nhau, tránh trường hợp ở thiết bị có viewpoirt nhỏ nhưng load ảnh kích thước lớn
- Default lazy loading (ảnh chỉ load khi xuất hiện ở viewport)
- Convert ảnh thành định dạng thích hợp browsers (webp, avif)

- Attribute width và height không phải kích thước ảnh mà là aspect-ratio (tỉ lệ) của ảnh

## Link
- Splitting code by routes (khác SPA - browser load tất cả code trong lần khởi tạo đầu tiên)
- 1 page bị lỗi => các page còn lại vẫn hoạt động bình thường
- Link component xuất hiện trong browser viewport => Nextjs tự động prefetch code từ route đó in the background

## usePathName()
- React hook => sử dụng trong client component
