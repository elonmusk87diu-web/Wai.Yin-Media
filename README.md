# Wai.Yin-Media
The greatest social media in the world
<!DOCTYPE html>
<html lang="zh-TW">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wai Yin Media - Facebook Style</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        primary: '#5D5CDE',
                        'primary-dark': '#4C4BC9',
                        facebook: '#1877F2', // 新增 Facebook 主色
                        'facebook-dark': '#155CBB',
                    }
                }
            }
        }
    </script>
    <style>
        .text-primary,
        .bg-primary,
        .focus\:ring-primary {
            --tw-text-opacity: 1;
            color: #1877F2;
            /* text-facebook */
        }

        .bg-primary {
            background-color: #1877F2;
            /* bg-facebook */
        }

        .hover\:bg-primary-dark:hover {
            background-color: #155CBB;
            /* hover:bg-facebook-dark */
        }
    </style>
</head>

<body class="bg-gray-100 dark:bg-gray-900 text-gray-900 dark:text-white transition-colors duration-300">

    <nav class="bg-white dark:bg-gray-800 border-b border-gray-200 dark:border-gray-700 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16">
                <div class="flex items-center">
                    <div class="flex-shrink-0">
                        <h1 class="text-2xl font-bold text-facebook">Wai Yin</h1>
                    </div>
                    <div class="hidden md:ml-6 md:flex md:space-x-8">
                        <a href="#" class="nav-link active" data-tab="home">
                            <i class="fas fa-newspaper mr-2"></i>動態消息
                        </a>
                        <a href="#" class="nav-link" data-tab="profile">
                            <i class="fas fa-user mr-2"></i>個人資料
                        </a>
                        <a href="#" class="nav-link" data-tab="friends">
                            <i class="fas fa-user-friends mr-2"></i>朋友
                        </a>
                        <a href="#" class="nav-link" data-tab="notifications">
                            <i class="fas fa-bell mr-2"></i>通知
                            <span id="notification-badge"
                                class="bg-red-500 text-white text-xs rounded-full px-2 py-1 ml-1">0</span>
                        </a>
                    </div>
                </div>
                <div class="flex items-center space-x-4">
                    <button id="auth-btn"
                        class="bg-facebook hover:bg-facebook-dark text-white px-4 py-2 rounded-lg transition-colors">
                        登入
                    </button>
                    <div id="user-menu" class="hidden relative">
                        <button id="user-menu-btn"
                            class="flex items-center space-x-2 text-sm bg-gray-200 dark:bg-gray-700 rounded-full p-2 hover:bg-gray-300 dark:hover:bg-gray-600 transition-colors">
                            <img id="user-avatar" class="w-8 h-8 rounded-full" src="" alt="Avatar">
                            <span id="user-name">用戶</span>
                        </button>
                        <div id="user-dropdown"
                            class="hidden absolute right-0 mt-2 w-48 bg-white dark:bg-gray-800 rounded-md shadow-lg py-1 z-50">
                            <button id="logout-btn"
                                class="block px-4 py-2 text-sm text-gray-700 dark:text-gray-300 hover:bg-gray-100 dark:hover:bg-gray-700 w-full text-left">
                                <i class="fas fa-sign-out-alt mr-2"></i>登出
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </nav>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <div id="auth-modal"
            class="hidden fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
            <div class="bg-white dark:bg-gray-800 p-8 rounded-lg shadow-lg max-w-md w-full mx-4">
                <div class="flex justify-between items-center mb-6">
                    <h2 id="auth-title" class="text-2xl font-bold">登入</h2>
                    <button id="close-modal" class="text-gray-500 hover:text-gray-700">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
                <form id="auth-form">
                    <div id="register-fields" class="hidden">
                        <div class="mb-4">
                            <label class="block text-sm font-medium mb-2">用戶名</label>
                            <input type="text" id="username"
                                class="w-full px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-facebook text-base bg-white dark:bg-gray-700"
                                placeholder="請輸入用戶名">
                        </div>
                    </div>
                    <div class="mb-4">
                        <label class="block text-sm font-medium mb-2">電子郵件</label>
                        <input type="email" id="email"
                            class="w-full px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-facebook text-base bg-white dark:bg-gray-700"
                            placeholder="請輸入電子郵件">
                    </div>
                    <div class="mb-6">
                        <label class="block text-sm font-medium mb-2">密碼</label>
                        <input type="password" id="password"
                            class="w-full px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-facebook text-base bg-white dark:bg-gray-700"
                            placeholder="請輸入密碼">
                    </div>
                    <button type="submit"
                        class="w-full bg-facebook hover:bg-facebook-dark text-white py-2 rounded-lg transition-colors">
                        <span id="auth-submit-text">登入</span>
                    </button>
                </form>
                <div class="mt-4 text-center">
                    <button id="toggle-auth" class="text-facebook hover:underline">
                        <span id="toggle-auth-text">還沒有帳戶?註冊</span>
                    </button>
                </div>
            </div>
        </div>

        <div id="profile-edit-modal"
            class="hidden fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
            <div class="bg-white dark:bg-gray-800 p-8 rounded-lg shadow-lg max-w-md w-full mx-4">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-bold">編輯個人資料</h2>
                    <button id="close-profile-modal" class="text-gray-500 hover:text-gray-700">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
                <form id="profile-edit-form">
                    <div class="mb-4">
                        <label class="block text-sm font-medium mb-2">用戶名</label>
                        <input type="text" id="profile-username"
                            class="w-full px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-facebook text-base bg-white dark:bg-gray-700">
                    </div>
                    <div class="mb-4">
                        <label class="block text-sm font-medium mb-2">個人簡介</label>
                        <textarea id="profile-bio"
                            class="w-full px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-facebook text-base bg-white dark:bg-gray-700 resize-none"
                            rows="3"></textarea>
                    </div>
                    <button type="submit"
                        class="w-full bg-facebook hover:bg-facebook-dark text-white py-2 rounded-lg transition-colors">
                        儲存變更
                    </button>
                </form>
            </div>
        </div>

        <div id="home-tab" class="tab-content">
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <div class="lg:col-span-1">
                    <div class="bg-white dark:bg-gray-800 rounded-lg shadow-lg p-6 mb-6">
                        <h3 class="text-lg font-bold mb-4">個人資訊</h3>
                        <div class="flex items-center space-x-3 mb-4">
                            <img id="sidebar-avatar" class="w-12 h-12 rounded-full" src="" alt="Avatar">
                            <div>
                                <p id="sidebar-username" class="font-semibold">請先登入</p>
                                <p id="sidebar-handle" class="text-sm text-gray-500">@guest</p>
                            </div>
                        </div>
                        <div class="grid grid-cols-3 gap-4 text-center">
                            <div>
                                <p id="sidebar-posts" class="font-bold text-lg">0</p>
                                <p class="text-sm text-gray-500">發文</p>
                            </div>
                            <div>
                                <p id="sidebar-friends" class="font-bold text-lg">0</p>
                                <p class="text-sm text-gray-500">朋友</p>
                            </div>
                            <div>
                                <p id="sidebar-following" class="font-bold text-lg">0</p>
                                <p class="text-sm text-gray-500">關注</p>
                            </div>
                        </div>
                    </div>
                    <div class="bg-white dark:bg-gray-800 rounded-lg shadow-lg p-6">
                        <h3 class="text-lg font-bold mb-4">熱門標籤</h3>
                        <div id="trending-tags" class="space-y-2">
                            </div>
                    </div>
                </div>

                <div class="lg:col-span-2">
                    <div id="create-post-section"
                        class="hidden bg-white dark:bg-gray-800 rounded-lg shadow-lg p-6 mb-6">
                        <div class="flex space-x-4">
                            <img id="create-post-avatar" class="w-10 h-10 rounded-full" src="" alt="Avatar">
                            <div class="flex-1">
                                <textarea id="post-content" placeholder="分享你的想法..."
                                    class="w-full p-3 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-facebook resize-none text-base bg-white dark:bg-gray-700"
                                    rows="3"></textarea>
                                <div class="flex justify-between items-center mt-4">
                                    <div class="flex space-x-4">
                                        <input type="file" id="image-upload" accept="image/*" class="hidden">
                                        <button id="image-btn"
                                            class="text-gray-500 hover:text-facebook transition-colors">
                                            <i class="fas fa-image"></i>
                                        </button>
                                        <button id="hashtag-btn"
                                            class="text-gray-500 hover:text-facebook transition-colors">
                                            <i class="fas fa-hashtag"></i>
                                        </button>
                                    </div>
                                    <button id="post-btn"
                                        class="bg-facebook hover:bg-facebook-dark text-white px-6 py-2 rounded-lg transition-colors">
                                        發布
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div id="posts-container" class="space-y-6">
                        </div>
                </div>
            </div>
        </div>

        <div id="profile-tab" class="tab-content hidden">
            <div class="max-w-4xl mx-auto">
                <div class="bg-white dark:bg-gray-800 rounded-lg shadow-lg p-8">
                    <div
                        class="flex flex-col md:flex-row items-center md:items-start space-y-4 md:space-y-0 md:space-x-8">
                        <img id="profile-avatar" class="w-32 h-32 rounded-full" src="" alt="Profile Avatar">
                        <div class="flex-1 text-center md:text-left">
                            <h2 id="profile-name" class="text-3xl font-bold mb-2">請先登入</h2>
                            <p id="profile-handle" class="text-gray-500 mb-4">@guest</p>
                            <p id="profile-bio" class="mb-6">請登入後編輯您的個人簡介</p>
                            <div class="flex justify-center md:justify-start space-x-6 mb-6">
                                <div class="text-center">
                                    <p id="profile-posts-count" class="font-bold text-xl">0</p>
                                    <p class="text-gray-500">發文</p>
                                </div>
                                <div class="text-center">
                                    <p id="profile-friends-count" class="font-bold text-xl">0</p>
                                    <p class="text-gray-500">朋友</p>
                                </div>
                                <div class="text-center">
                                    <p id="profile-following-count" class="font-bold text-xl">0</p>
                                    <p class="text-gray-500">關注</p>
                                </div>
                            </div>
                            <button id="edit-profile-btn"
                                class="hidden bg-facebook hover:bg-facebook-dark text-white px-6 py-2 rounded-lg transition-colors">
                                編輯個人資料
                            </button>
                        </div>
                    </div>
                </div>

                <div class="mt-8">
                    <h3 class="text-xl font-bold mb-6">我的發文</h3>
                    <div id="user-posts-container"
                        class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                        </div>
                </div>
            </div>
        </div>

        <div id="friends-tab" class="tab-content hidden">
            <div class="max-w-4xl mx-auto">
                <h2 class="text-2xl font-bold mb-6">朋友與請求</h2>
                <div id="friend-requests-container"
                    class="bg-white dark:bg-gray-800 rounded-lg shadow-lg p-6 mb-8">
                    <h3 class="text-xl font-semibold mb-4 border-b pb-2">朋友請求 (0)</h3>
                    </div>
                <div id="friends-list-container"
                    class="bg-white dark:bg-gray-800 rounded-lg shadow-lg p-6">
                    <h3 class="text-xl font-semibold mb-4 border-b pb-2">所有朋友 (0)</h3>
                    <div id="friends-container" class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        </div>
                </div>
            </div>
        </div>


        <div id="notifications-tab" class="tab-content hidden">
            <div class="max-w-4xl mx-auto">
                <h2 class="text-2xl font-bold mb-6">通知</h2>
                <div id="notifications-container"
                    class="bg-white dark:bg-gray-800 rounded-lg shadow-lg divide-y divide-gray-200 dark:divide-gray-700">
                    </div>
            </div>
        </div>

    </div>

    <nav class="md:hidden fixed bottom-0 left-0 right-0 bg-white dark:bg-gray-800 border-t border-gray-200 dark:border-gray-700">
        <div class="flex justify-around py-2">
            <button class="nav-link-mobile active" data-tab="home">
                <i class="fas fa-newspaper text-xl"></i>
            </button>
            <button class="nav-link-mobile" data-tab="profile">
                <i class="fas fa-user text-xl"></i>
            </button>
            <button class="nav-link-mobile" data-tab="friends">
                <i class="fas fa-user-friends text-xl"></i>
            </button>
            <button class="nav-link-mobile" data-tab="notifications">
                <i class="fas fa-bell text-xl"></i>
            </button>
        </div>
    </nav>

    <script>
        // 應用程式狀態管理
        class AppState {
            constructor() {
                this.currentUser = null;
                this.users = new Map();
                this.posts = [];
                this.notifications = [];
                this.isLoggedIn = false;
                this.nextUserId = 1;
                this.nextPostId = 1;
                this.nextNotificationId = 1;
                this.nextCommentId = 1; // 新增：評論 ID
                this.hashtags = new Map();
                this.comments = []; // 新增：評論列表
                this.initializeApp();
            }

            initializeApp() {
                this.createSampleUsers();
                this.createSamplePosts();
                this.createSampleNotifications();
                this.updateTrendingTags();
            }

            // --- USER & AUTH METHODS (保持原樣，新增 friend 相關屬性) ---
            createSampleUsers() {
                const sampleUsers = [{
                    username: '林小雅',
                    email: 'alice@example.com',
                    bio: '喜歡攝影和旅行的設計師',
                    avatar: 'https://ui-avatars.com/api/?name=林小雅&background=FF6B6B&color=fff',
                    posts: 24
                }, {
                    username: '王大明',
                    email: 'bob@example.com',
                    bio: '程式設計師|咖啡愛好者 喜歡分享技術心得',
                    avatar: 'https://ui-avatars.com/api/?name=王大明&background=4ECDC4&color=fff',
                    posts: 18
                }, {
                    username: '陳美麗',
                    email: 'charlie@example.com',
                    bio: '美食評論家 |分享生活中的美好時光',
                    avatar: 'https://ui-avatars.com/api/?name=陳美麗&background=45B7D1&color=fff',
                    posts: 32
                }];

                sampleUsers.forEach(userData => {
                    const user = this.createUser(userData.username, userData.email, '123456', userData.bio);
                    user.avatar = userData.avatar;
                    user.postsCount = userData.posts;
                });

                // 模擬朋友和關注關係
                const user1 = this.users.get(1);
                const user2 = this.users.get(2);
                const user3 = this.users.get(3);

                // 設置 user1 和 user2 互為好友
                user1.friends.add(user2.id);
                user2.friends.add(user1.id);
                // 設置 user3 關注 user1
                user3.following.add(user1.id);
            }

            createUser(username, email, password, bio = '') {
                const user = {
                    id: this.nextUserId++,
                    username,
                    email,
                    password,
                    bio,
                    avatar: `https://ui-avatars.com/api/?name=${encodeURIComponent(username)}&background=1877F2&color=fff`, // Facebook 藍色
                    postsCount: 0,
                    // 新增/修改關係屬性
                    friends: new Set(), // 好友 (取代 followers/following)
                    following: new Set(), // 關注 (例如名人/公眾人物)
                    friendRequestsReceived: new Set(),
                    friendRequestsSent: new Set(),
                    joinDate: new Date()
                };
                this.users.set(user.id, user);
                return user;
            }

            login(email, password) {
                for (let user of this.users.values()) {
                    if (user.email === email && user.password === password) {
                        this.currentUser = user;
                        this.isLoggedIn = true;
                        return {
                            success: true,
                            user
                        };
                    }
                }
                return {
                    success: false,
                    message: '電子郵件或密碼錯誤'
                };
            }

            register(username, email, password) {
                for (let user of this.users.values()) {
                    if (user.email === email) {
                        return {
                            success: false,
                            message: '電子郵件已被使用'
                        };
                    }
                }

                const user = this.createUser(username, email, password);
                this.currentUser = user;
                this.isLoggedIn = true;
                return {
                    success: true,
                    user
                };
            }

            logout() {
                this.currentUser = null;
                this.isLoggedIn = false;
            }

            // --- FRIENDSHIP METHODS (新增) ---
            getFriends(userId) {
                const user = this.users.get(userId);
                return user ? Array.from(user.friends).map(id => this.users.get(id)) : [];
            }

            getFriendRequestsReceived(userId) {
                const user = this.users.get(userId);
                return user ? Array.from(user.friendRequestsReceived).map(id => this.users.get(id)) : [];
            }

            // 模擬發送好友請求
            sendFriendRequest(toUserId) {
                if (!this.currentUser || this.currentUser.id === toUserId) return false;
                const sender = this.currentUser;
                const receiver = this.users.get(toUserId);

                if (receiver && !sender.friends.has(toUserId) && !sender.friendRequestsSent.has(toUserId)) {
                    sender.friendRequestsSent.add(toUserId);
                    receiver.friendRequestsReceived.add(sender.id);
                    this.addNotification('friend_request', sender.id, `向你發送了好友請求`);
                    return true;
                }
                return false;
            }

            // 模擬接受好友請求
            acceptFriendRequest(fromUserId) {
                if (!this.currentUser) return false;
                const receiver = this.currentUser;
                const sender = this.users.get(fromUserId);

                if (sender && receiver.friendRequestsReceived.has(fromUserId)) {
                    // 移除請求
                    receiver.friendRequestsReceived.delete(fromUserId);
                    sender.friendRequestsSent.delete(receiver.id);
                    // 建立好友關係
                    receiver.friends.add(fromUserId);
                    sender.friends.add(receiver.id);

                    this.addNotification('friend_accepted', fromUserId, `接受了你的好友請求`);
                    return true;
                }
                return false;
            }


            // --- POST & COMMENT METHODS (優化) ---
            createPost(userId, content, image = null) {
                const post = {
                    id: this.nextPostId++,
                    userId,
                    content,
                    image,
                    timestamp: Date.now(),
                    reactions: new Map(), // { userId: 'like' | 'love' | 'haha', ... }
                    commentsCount: 0,
                    shares: 0,
                };
                this.posts.unshift(post);

                // 更新用戶發文數
                if (this.users.has(userId)) {
                    this.users.get(userId).postsCount++;
                }

                this.extractHashtags(content);
                return post;
            }

            createSamplePosts() {
                const samplePosts = [{
                    userId: 1,
                    content: '今天天氣真好!和朋友們一起去了海邊,拍了很多美照大家週末愉快! #攝影 #海邊 #週末',
                    timestamp: Date.now() - 2 * 60 * 60 * 1000,
                    image: 'https://picsum.photos/600/400?random=1'
                }, {
                    userId: 2,
                    content: '剛完成了一個新的網站專案!使用了最新的前端技術,效果非常棒 分享給大家一些開發心得...#程式設計#前端開發#技術分享',
                    timestamp: Date.now() - 5 * 60 * 60 * 1000,
                }, {
                    userId: 3,
                    content: '今天發現了一家超棒的拉麵店!湯頭濃郁,麵條Q彈,真的是人間美味推薦給所有美食愛好者! #美食#拉麵#推薦',
                    timestamp: Date.now() - 8 * 60 * 60 * 1000,
                    image: 'https://picsum.photos/600/400?random=2'
                }, {
                    userId: 1,
                    content: '分享一些攝影小技巧:黃金時段拍照真的差很多!日出日落的光線最美了 #攝影技巧 #黃金時段',
                    timestamp: Date.now() - 24 * 60 * 60 * 1000
                }];

                samplePosts.forEach(postData => {
                    const post = this.createPost(postData.userId, postData.content, postData.image);
                    post.timestamp = postData.timestamp;
                    // 模擬一些反應
                    if (post.id === 1) {
                        this.toggleReaction(post.id, 2, 'like');
                        this.toggleReaction(post.id, 3, 'love');
                    }
                    if (post.id === 2) {
                        this.toggleReaction(post.id, 1, 'haha');
                    }
                    // 模擬一些評論
                    this.addComment(post.id, 2, '太棒了！下次帶我一起去！', post.timestamp + 30 * 60 * 1000);
                    this.addComment(post.id, 3, '風景真美！', post.timestamp + 60 * 60 * 1000);
                });
            }

            // 切換貼文反應 (優化)
            toggleReaction(postId, userId, reactionType) {
                const post = this.posts.find(p => p.id === postId);
                if (!post) return null;

                const currentReaction = post.reactions.get(userId);
                let newReaction = reactionType;
                let notificationMessage = '';
                let added = false;

                if (currentReaction === reactionType) {
                    // 取消反應
                    post.reactions.delete(userId);
                    newReaction = null;
                } else {
                    // 更改或新增反應
                    post.reactions.set(userId, reactionType);
                    added = true;
                    if (added && post.userId !== userId) {
                        notificationMessage = reactionType === 'like' ? '喜歡了你的發文' :
                            reactionType === 'love' ? '給你的發文一個愛心' :
                            reactionType === 'haha' ? '對你的發文笑了' :
                            '對你的發文有了新的反應';
                        this.addNotification('reaction', userId, notificationMessage, null, postId);
                    }
                }
                return {
                    currentReaction: newReaction,
                    isNew: added
                };
            }

            // 獲取反應總數 (優化)
            getPostReactionsSummary(postId) {
                const post = this.posts.find(p => p.id === postId);
                if (!post) return {
                    total: 0,
                    types: {}
                };

                const total = post.reactions.size;
                const types = {};
                for (let reaction of post.reactions.values()) {
                    types[reaction] = (types[reaction] || 0) + 1;
                }
                return {
                    total,
                    types
                };
            }

            // 新增評論 (新增)
            addComment(postId, userId, content, timestamp = Date.now()) {
                const post = this.posts.find(p => p.id === postId);
                if (!post || !content) return null;

                const comment = {
                    id: this.nextCommentId++,
                    postId,
                    userId,
                    content,
                    timestamp
                };
                this.comments.unshift(comment);
                post.commentsCount++; // 更新貼文的評論計數

                // 添加通知 (如果評論的不是自己的貼文)
                if (post.userId !== userId) {
                    const preview = content.substring(0, 10) + (content.length > 10 ? '...' : '');
                    this.addNotification('comment', userId, `評論了你的發文:「${preview}」`, null, postId);
                }

                return comment;
            }

            // 獲取貼文的評論
            getPostComments(postId) {
                return this.comments.filter(c => c.postId === postId).sort((a, b) => a.timestamp - b.timestamp);
            }


            // --- NOTIFICATION METHODS (優化) ---
            createSampleNotifications() {
                // 為了讓範例通知更有意義，這裡調整了 fromUserId 為範例用戶
                const notifications = [{
                    type: 'reaction',
                    fromUserId: 2,
                    message: '喜歡了你的發文',
                    timestamp: Date.now() - 2 * 60 * 60 * 1000,
                    postId: 1
                }, {
                    type: 'friend_request',
                    fromUserId: 3,
                    message: '向你發送了好友請求',
                    timestamp: Date.now() - 5 * 60 * 60 * 1000,
                }, {
                    type: 'comment',
                    fromUserId: 1,
                    message: '評論了你的發文:「很棒的分享...」',
                    timestamp: Date.now() - 24 * 60 * 60 * 1000,
                    postId: 2
                }];
                notifications.forEach(notif => {
                    this.addNotification(notif.type, notif.fromUserId, notif.message, notif.timestamp, notif.postId);
                });
            }

            addNotification(type, fromUserId, message, timestamp = Date.now(), postId = null) {
                const notification = {
                    id: this.nextNotificationId++,
                    type,
                    fromUserId,
                    message,
                    timestamp,
                    read: false,
                    postId // 新增：關聯的貼文ID
                };
                this.notifications.unshift(notification);
                return notification;
            }

            // --- UTILITY METHODS (保持或略微修改) ---

            extractHashtags(content) {
                const hashtags = content.match(/#[\u4e00-\u9fa5a-zA-Z0-9_]+/g);
                if (hashtags) {
                    hashtags.forEach(tag => {
                        const cleanTag = tag.substring(1);
                        this.hashtags.set(cleanTag, (this.hashtags.get(cleanTag) || 0) + 1);
                    });
                }
            }

            updateTrendingTags() {
                const sortedTags = Array.from(this.hashtags.entries())
                    .sort((a, b) => b[1] - a[1])
                    .slice(0, 8);

                const container = document.getElementById('trending-tags');
                container.innerHTML = sortedTags.map(([tag, count]) =>
                    `<a href="#" class="block text-facebook hover:underline">#${tag} <span class="text-gray-500 text-xs">(${count})</span></a>`
                ).join('');
            }

            getFormattedTime(timestamp) {
                const now = Date.now();
                const diff = now - timestamp;
                const minutes = Math.floor(diff / (1000 * 60));
                const hours = Math.floor(diff / (1000 * 60 * 60));
                const days = Math.floor(diff / (1000 * 60 * 60 * 24));

                if (minutes < 1) return '剛剛';
                if (minutes < 60) return `${minutes}分鐘前`;
                if (hours < 24) return `${hours}小時前`;
                return `${days}天前`;
            }

            updateProfile(username, bio) {
                if (this.currentUser) {
                    this.currentUser.username = username;
                    this.currentUser.bio = bio;
                    return true;
                }
                return false;
            }
        }

        // 初始化應用程式
        const app = new AppState();

        // Dark mode detection (保持原樣)
        if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
            document.documentElement.classList.add('dark');
        }
        window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', event => {
            if (event.matches) {
                document.documentElement.classList.add('dark');
            } else {
                document.documentElement.classList.remove('dark');
            }
        });

        // DOM 元素 (保持原樣)
        const elements = {
            authModal: document.getElementById('auth-modal'),
            authBtn: document.getElementById('auth-btn'),
            closeModal: document.getElementById('close-modal'),
            toggleAuth: document.getElementById('toggle-auth'),
            authForm: document.getElementById('auth-form'),
            authTitle: document.getElementById('auth-title'),
            authSubmitText: document.getElementById('auth-submit-text'),
            toggleAuthText: document.getElementById('toggle-auth-text'),
            registerFields: document.getElementById('register-fields'),
            userMenu: document.getElementById('user-menu'),
            userMenuBtn: document.getElementById('user-menu-btn'),
            userDropdown: document.getElementById('user-dropdown'),
            logoutBtn: document.getElementById('logout-btn'),
            createPostSection: document.getElementById('create-post-section'),
            postBtn: document.getElementById('post-btn'),
            postContent: document.getElementById('post-content'),
            postsContainer: document.getElementById('posts-container'),
            imageBtn: document.getElementById('image-btn'),
            imageUpload: document.getElementById('image-upload'),
            profileEditModal: document.getElementById('profile-edit-modal'),
            editProfileBtn: document.getElementById('edit-profile-btn'),
            closeProfileModal: document.getElementById('close-profile-modal'),
            profileEditForm: document.getElementById('profile-edit-form'),
            notificationBadge: document.getElementById('notification-badge'),
            // 新增好友相關
            friendRequestsContainer: document.getElementById('friend-requests-container'),
            friendsContainer: document.getElementById('friends-container'),
        };

        // --- 登入/註冊/登出 (保持原樣) ---
        let isLogin = true;
        elements.authBtn.addEventListener('click', () => {
            elements.authModal.classList.remove('hidden');
        });
        elements.closeModal.addEventListener('click', () => {
            elements.authModal.classList.add('hidden');
        });
        elements.toggleAuth.addEventListener('click', () => {
            isLogin = !isLogin;
            if (isLogin) {
                elements.authTitle.textContent = '登入';
                elements.authSubmitText.textContent = '登入';
                elements.toggleAuthText.textContent = '還沒有帳戶?註冊';
                elements.registerFields.classList.add('hidden');
            } else {
                elements.authTitle.textContent = '註冊';
                elements.authSubmitText.textContent = '註冊';
                elements.toggleAuthText.textContent = '已有帳戶?登入';
                elements.registerFields.classList.remove('hidden');
            }
        });
        elements.authForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const email = document.getElementById('email').value.trim();
            const password = document.getElementById('password').value.trim();

            if (!email || !password) {
                showNotification('請填寫所有必填欄位', 'error');
                return;
            }
            let result;
            if (isLogin) {
                result = app.login(email, password);
            } else {
                const username = document.getElementById('username').value.trim();
                if (!username) {
                    showNotification('請輸入用戶名', 'error');
                    return;
                }
                result = app.register(username, email, password);
            }
            if (result.success) {
                elements.authModal.classList.add('hidden');
                updateUIAfterLogin();
                showNotification(isLogin ? '登入成功 🎉' : '註冊成功 🎉', 'success');
                elements.authForm.reset();
            } else {
                showNotification(result.message, 'error');
            }
        });

        elements.userMenuBtn.addEventListener('click', () => {
            elements.userDropdown.classList.toggle('hidden');
        });
        elements.logoutBtn.addEventListener('click', () => {
            app.logout();
            updateUIAfterLogout();
            elements.userDropdown.classList.add('hidden');
            showNotification('已登出', 'info');
        });
        document.addEventListener('click', (e) => {
            if (elements.userMenu && !elements.userMenu.contains(e.target)) {
                elements.userDropdown.classList.add('hidden');
            }
        });


        // --- 發文/圖片 (保持原樣) ---
        elements.postBtn.addEventListener('click', () => {
            const content = elements.postContent.value.trim();
            if (content && app.isLoggedIn) {
                app.createPost(app.currentUser.id, content);
                elements.postContent.value = '';
                renderPosts();
                updateUserStats();
                app.updateTrendingTags();
                showNotification('發文成功 🎉', 'success');
            } else if (!app.isLoggedIn) {
                showNotification('請先登入', 'error');
            } else {
                showNotification('請輸入內容', 'error');
            }
        });
        elements.imageBtn.addEventListener('click', () => {
            elements.imageUpload.click();
        });
        elements.imageUpload.addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (file) {
                // 實際應用中，您需要將此文件上傳到伺服器並獲得 URL
                showNotification(`圖片已選擇: ${file.name} (演示功能)`, 'info');
            }
        });


        // --- 個人資料編輯 (保持原樣) ---
        elements.editProfileBtn.addEventListener('click', () => {
            if (app.currentUser) {
                document.getElementById('profile-username').value = app.currentUser.username;
                document.getElementById('profile-bio').value = app.currentUser.bio;
                elements.profileEditModal.classList.remove('hidden');
            }
        });
        elements.closeProfileModal.addEventListener('click', () => {
            elements.profileEditModal.classList.add('hidden');
        });
        elements.profileEditForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const username = document.getElementById('profile-username').value.trim();
            const bio = document.getElementById('profile-bio').value.trim();

            if (username) {
                app.updateProfile(username, bio);
                updateUserProfile();
                elements.profileEditModal.classList.add('hidden');
                showNotification('個人資料已更新', 'success');
            } else {
                showNotification('用戶名不能為空', 'error');
            }
        });


        // --- UI 更新函數 (修改/新增) ---
        function updateUIAfterLogin() {
            elements.authBtn.classList.add('hidden');
            elements.userMenu.classList.remove('hidden');
            elements.createPostSection.classList.remove('hidden');
            elements.editProfileBtn.classList.remove('hidden');

            updateUserProfile();
            updateUserStats();
            renderPosts();
            renderNotifications();
            renderFriendsTab(); // 新增渲染好友列表
        }

        function updateUIAfterLogout() {
            elements.authBtn.classList.remove('hidden');
            elements.userMenu.classList.add('hidden');
            elements.createPostSection.classList.add('hidden');
            elements.editProfileBtn.classList.add('hidden');

            // 重置用戶界⾯
            document.getElementById('sidebar-username').textContent = '請先登入';
            document.getElementById('sidebar-handle').textContent = '@guest';
            document.getElementById('sidebar-posts').textContent = '0';
            document.getElementById('sidebar-friends').textContent = '0'; // 修改
            document.getElementById('sidebar-following').textContent = '0';

            document.getElementById('profile-name').textContent = '請先登入';
            document.getElementById('profile-handle').textContent = '@guest';
            document.getElementById('profile-bio').textContent = '請登入後編輯您的個人簡介';

            renderPosts();
            renderFriendsTab(); // 重置好友頁面
        }

        function updateUserProfile() {
            if (app.currentUser) {
                const user = app.currentUser;

                document.getElementById('user-name').textContent = user.username;
                document.getElementById('user-avatar').src = user.avatar;
                document.getElementById('sidebar-avatar').src = user.avatar;
                document.getElementById('sidebar-username').textContent = user.username;
                document.getElementById('sidebar-handle').textContent = `@${user.username.toLowerCase()}`;
                document.getElementById('create-post-avatar').src = user.avatar;

                document.getElementById('profile-avatar').src = user.avatar;
                document.getElementById('profile-name').textContent = user.username;
                document.getElementById('profile-handle').textContent = `@${user.username.toLowerCase()}`;
                document.getElementById('profile-bio').textContent = user.bio || '這位用戶還沒有設置個人簡介';
            }
        }

        function updateUserStats() {
            if (app.currentUser) {
                const user = app.currentUser;

                document.getElementById('sidebar-posts').textContent = user.postsCount;
                document.getElementById('sidebar-friends').textContent = user.friends.size; // 修改
                document.getElementById('sidebar-following').textContent = user.following.size;

                document.getElementById('profile-posts-count').textContent = user.postsCount;
                document.getElementById('profile-friends-count').textContent = user.friends.size; // 修改
                document.getElementById('profile-following-count').textContent = user.following.size;
            }
        }


        // --- 貼文渲染 (大幅修改以支援 Reaction 和 Comment) ---

        function renderPosts() {
            elements.postsContainer.innerHTML = '';

            app.posts.forEach(post => {
                const user = app.users.get(post.userId);
                if (user) {
                    const postElement = createPostElement(post, user);
                    elements.postsContainer.appendChild(postElement);
                }
            });
        }

        function createPostElement(post, user) {
            const postDiv = document.createElement('div');
            postDiv.className = 'bg-white dark:bg-gray-800 rounded-lg shadow-lg p-6';

            // 獲取反應摘要
            const reactions = app.getPostReactionsSummary(post.id);
            const userReaction = app.currentUser ? post.reactions.get(app.currentUser.id) : null;

            // 根據 Reaction 類型決定圖示和顏色
            const reactionIcons = {
                like: '<i class="fas fa-thumbs-up text-facebook"></i>',
                love: '<i class="fas fa-heart text-red-500"></i>',
                haha: '<i class="fas fa-laugh-squint text-yellow-500"></i>',
                // 可以添加更多
            };

            const userReactionIcon = userReaction ? reactionIcons[userReaction] : '<i class="far fa-thumbs-up"></i>';
            const userReactionText = userReaction ? (userReaction === 'like' ? '讚' : userReaction.charAt(0).toUpperCase() + userReaction.slice(1)) : '讚';


            postDiv.innerHTML = `
                <div class="flex items-center space-x-3 mb-4">
                    <img class="w-10 h-10 rounded-full" src="${user.avatar}" alt="${user.username}">
                    <div>
                        <p class="font-semibold">${user.username}</p>
                        <p class="text-sm text-gray-500">${app.getFormattedTime(post.timestamp)}</p>
                    </div>
                </div>
                <p class="mb-4 whitespace-pre-wrap">${formatPostContent(post.content)}</p>
                ${post.image ?
                `<img class="w-full h-64 object-cover rounded-lg mb-4" src="${post.image}" alt="Post image">` : ''}

                <div class="flex justify-between items-center text-gray-500 border-b dark:border-gray-700 pb-2 mb-2 text-sm">
                    ${reactions.total > 0 ?
                    `<div class="flex items-center space-x-1">
                        ${Object.keys(reactions.types).slice(0, 3).map(type => reactionIcons[type]).join('')}
                        <span>${reactions.total}</span>
                    </div>` : ''}
                    <div>
                        <span>${post.commentsCount} 評論</span>
                    </div>
                </div>

                <div class="flex justify-around text-gray-500">
                    <button class="flex items-center space-x-2 p-2 w-1/3 justify-center hover:bg-gray-100 dark:hover:bg-gray-700 rounded-lg reaction-btn" data-post-id="${post.id}">
                        ${userReactionIcon}
                        <span class="${userReaction ? 'font-bold text-facebook' : ''}">${userReactionText}</span>
                    </button>
                    <button class="flex items-center space-x-2 p-2 w-1/3 justify-center hover:bg-gray-100 dark:hover:bg-gray-700 rounded-lg comment-toggle-btn" data-post-id="${post.id}">
                        <i class="far fa-comment-alt"></i>
                        <span>評論</span>
                    </button>
                    <button class="flex items-center space-x-2 p-2 w-1/3 justify-center hover:bg-gray-100 dark:hover:bg-gray-700 rounded-lg">
                        <i class="fas fa-share"></i>
                        <span>分享</span>
                    </button>
                </div>

                <div class="comment-section mt-4 pt-4 border-t dark:border-gray-700 hidden">
                    <div class="comment-input flex space-x-2 mb-4">
                        <img class="w-8 h-8 rounded-full" src="${app.currentUser ? app.currentUser.avatar : ''}" alt="My Avatar">
                        <input type="text" data-post-id="${post.id}" placeholder="撰寫評論..." 
                            class="flex-1 p-2 rounded-full border dark:border-gray-600 focus:outline-none focus:ring-1 focus:ring-facebook bg-gray-100 dark:bg-gray-700 text-sm comment-text-input">
                    </div>
                    <div class="comments-list space-y-3">
                        </div>
                </div>
            `;

            // 綁定 Reaction 點擊事件
            const reactionBtn = postDiv.querySelector('.reaction-btn');
            reactionBtn.addEventListener('click', (e) => {
                if (!app.isLoggedIn) {
                    showNotification('請先登入才能互動', 'error');
                    return;
                }
                // 這裡簡化為點擊即切換到 'like'
                const reactionResult = app.toggleReaction(post.id, app.currentUser.id, 'like');
                
                // 重新渲染貼文以更新 Reactions 總數和按鈕狀態
                renderPosts(); 
                // 或者更精確地更新這個單一貼文元素
            });

            // 綁定 Comment Toggle 點擊事件
            const commentToggleBtn = postDiv.querySelector('.comment-toggle-btn');
            const commentSection = postDiv.querySelector('.comment-section');
            const commentsList = postDiv.querySelector('.comments-list');

            commentToggleBtn.addEventListener('click', () => {
                const isHidden = commentSection.classList.toggle('hidden');
                if (!isHidden) {
                    // 只有在顯示時才渲染評論
                    renderComments(post.id, commentsList);
                }
            });

            // 綁定評論發布事件 (按下 Enter)
            const commentInput = postDiv.querySelector('.comment-text-input');
            if (commentInput) {
                commentInput.addEventListener('keypress', function(e) {
                    if (e.key === 'Enter' && !e.shiftKey) {
                        e.preventDefault();
                        const content = this.value.trim();
                        if (content) {
                            app.addComment(post.id, app.currentUser.id, content);
                            this.value = '';
                            showNotification('評論已發布', 'success');
                            renderComments(post.id, commentsList); // 重新渲染評論列表
                            renderPosts(); // 重新渲染貼文以更新評論計數
                        }
                    }
                });
            }

            return postDiv;
        }

        function formatPostContent(content) {
            // 將 hashtags 轉換為可點擊的連結
            return content.replace(/#([\u4e00-\u9fa5a-zA-Z0-9_]+)/g,
                '<span class="text-facebook font-medium">#$1</span>');
        }


        // --- 評論渲染 (新增) ---
        function renderComments(postId, containerElement) {
            const comments = app.getPostComments(postId);
            containerElement.innerHTML = '';

            comments.forEach(comment => {
                const user = app.users.get(comment.userId);
                if (user) {
                    const commentElement = document.createElement('div');
                    commentElement.className = 'flex space-x-2';
                    commentElement.innerHTML = `
                        <img class="w-7 h-7 rounded-full" src="${user.avatar}" alt="${user.username}">
                        <div class="flex-1">
                            <div class="bg-gray-100 dark:bg-gray-700 p-2 rounded-xl">
                                <span class="font-semibold text-sm">${user.username}</span>
                                <p class="text-sm">${comment.content}</p>
                            </div>
                            <span class="text-xs text-gray-500 ml-2">${app.getFormattedTime(comment.timestamp)}</span>
                        </div>
                    `;
                    containerElement.appendChild(commentElement);
                }
            });
        }


        // --- 好友頁面渲染 (新增) ---
        function renderFriendsTab() {
            if (!app.isLoggedIn) {
                elements.friendRequestsContainer.innerHTML = '<p class="p-4 text-gray-500">請先登入以查看朋友資訊。</p>';
                elements.friendsContainer.innerHTML = '';
                return;
            }

            const currentUserId = app.currentUser.id;
            const requests = app.getFriendRequestsReceived(currentUserId);
            const friends = app.getFriends(currentUserId);

            // 1. 渲染好友請求
            const requestTitle = elements.friendRequestsContainer.querySelector('h3');
            if (requestTitle) requestTitle.textContent = `朋友請求 (${requests.length})`;

            let requestsHtml = '';
            if (requests.length === 0) {
                requestsHtml = '<p class="text-gray-500">目前沒有待處理的好友請求。</p>';
            } else {
                requestsHtml = requests.map(user => `
                    <div class="flex justify-between items-center p-2 border-b dark:border-gray-700 last:border-b-0">
                        <div class="flex items-center space-x-3">
                            <img class="w-10 h-10 rounded-full" src="${user.avatar}" alt="${user.username}">
                            <span class="font-semibold">${user.username}</span>
                        </div>
                        <button data-user-id="${user.id}" class="accept-friend-btn bg-facebook hover:bg-facebook-dark text-white text-sm px-3 py-1 rounded-lg">
                            接受
                        </button>
                    </div>
                `).join('');
            }
            elements.friendRequestsContainer.innerHTML = requestTitle ? requestTitle.outerHTML + requestsHtml : requestsHtml;

            // 2. 渲染好友列表
            const friendsTitle = elements.friendsListContainer.querySelector('h3');
            if (friendsTitle) friendsTitle.textContent = `所有朋友 (${friends.length})`;

            let friendsHtml = '';
            if (friends.length === 0) {
                friendsHtml = '<p class="p-4 text-gray-500">你還沒有任何朋友。</p>';
            } else {
                friendsHtml = friends.map(user => `
                    <div class="flex items-center space-x-3 bg-gray-50 dark:bg-gray-700 p-3 rounded-lg">
                        <img class="w-12 h-12 rounded-full" src="${user.avatar}" alt="${user.username}">
                        <div>
                            <p class="font-semibold">${user.username}</p>
                            <p class="text-sm text-gray-500">${user.bio || '沒有簡介'}</p>
                        </div>
                    </div>
                `).join('');
            }
            elements.friendsContainer.innerHTML = friendsHtml;

            // 3. 綁定事件
            elements.friendRequestsContainer.querySelectorAll('.accept-friend-btn').forEach(button => {
                button.addEventListener('click', (e) => {
                    const fromUserId = parseInt(e.target.dataset.userId);
                    if (app.acceptFriendRequest(fromUserId)) {
                        showNotification('已接受好友請求 🎉', 'success');
                        renderFriendsTab(); // 重新渲染頁面
                        updateUserStats();
                    }
                });
            });
        }


        // --- 通知渲染 (保持原樣) ---
        function renderNotifications() {
            const container = document.getElementById('notifications-container');
            container.innerHTML = '';

            if (app.notifications.length === 0) {
                container.innerHTML = '<p class="p-6 text-gray-500 text-center">目前沒有通知</p>';
                elements.notificationBadge.textContent = '0';
                return;
            }

            app.notifications.forEach(notification => {
                const fromUser = app.users.get(notification.fromUserId);
                if (fromUser) {
                    const notifElement = document.createElement('div');
                    notifElement.className = `p-4 hover:bg-gray-50 dark:hover:bg-gray-700 transition-colors ${!notification.read ? 'bg-blue-50 dark:bg-blue-900' : ''}`;

                    let icon;
                    if (notification.type === 'reaction') {
                        icon = '<i class="fas fa-thumbs-up text-facebook"></i>';
                    } else if (notification.type === 'comment') {
                        icon = '<i class="fas fa-comment-dots text-green-500"></i>';
                    } else if (notification.type === 'friend_request') {
                        icon = '<i class="fas fa-user-plus text-yellow-500"></i>';
                    } else if (notification.type === 'friend_accepted') {
                        icon = '<i class="fas fa-user-check text-green-500"></i>';
                    } else {
                        icon = '<i class="fas fa-bell text-gray-500"></i>';
                    }


                    notifElement.innerHTML = `
                        <div class="flex items-start space-x-3">
                            <div class="pt-1">${icon}</div>
                            <img class="w-10 h-10 rounded-full" src="${fromUser.avatar}" alt="${fromUser.username}">
                            <div class="flex-1">
                                <p><span class="font-semibold">${fromUser.username}</span> ${notification.message}</p>
                                <p class="text-xs text-gray-500">${app.getFormattedTime(notification.timestamp)}</p>
                            </div>
                            ${!notification.read ? '<div class="w-2 h-2 mt-2 bg-facebook rounded-full"></div>' : ''}
                        </div>
                    `;

                    container.appendChild(notifElement);
                }
            });

            const unreadCount = app.notifications.filter(n => !n.read).length;
            elements.notificationBadge.textContent = unreadCount;
            elements.notificationBadge.classList.toggle('hidden', unreadCount === 0);
        }

        // --- 導航功能 (新增朋友頁面) ---
        const navLinks = document.querySelectorAll('.nav-link, .nav-link-mobile');
        const tabContents = document.querySelectorAll('.tab-content');
        navLinks.forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const targetTab = link.getAttribute('data-tab');

                navLinks.forEach(nl => nl.classList.remove('active'));
                link.classList.add('active');

                tabContents.forEach(tab => tab.classList.add('hidden'));

                document.getElementById(`${targetTab}-tab`).classList.remove('hidden');

                if (targetTab === 'notifications') {
                    app.notifications.forEach(n => n.read = true);
                    renderNotifications();
                } else if (targetTab === 'friends') {
                    renderFriendsTab();
                }
            });
        });


        // --- 通知系統 (修改顏色為 Facebook 藍) ---
        function showNotification(message, type = 'info') {
            const notification = document.createElement('div');
            notification.className = `fixed top-4 right-4 p-4 rounded-lg shadow-lg z-50 transition-all transform translate-x-full max-w-sm`;

            if (type === 'success') {
                notification.className += ' bg-green-500 text-white';
            } else if (type === 'error') {
                notification.className += ' bg-red-500 text-white';
            } else {
                notification.className += ' bg-facebook text-white'; // info 顏色使用 facebook 藍
            }

            notification.innerHTML = `
                <div class="flex items-center space-x-2">
                    <span>${message}</span>
                    <button onclick="this.parentElement.parentElement.remove()" class="ml-2 hover:bg-black hover:bg-opacity-20 rounded px-2 py-1">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
            `;
            document.body.appendChild(notification);

            setTimeout(() => {
                notification.classList.remove('translate-x-full');
            }, 100);

            setTimeout(() => {
                notification.classList.add('translate-x-full');
                setTimeout(() => {
                    if (notification.parentNode) {
                        notification.remove();
                    }
                }, 300);
            }, 4000);
        }

        // --- 初始化 CSS 樣式 (修改顏色) ---
        const style = document.createElement('style');
        style.textContent = `
            .nav-link {
                @apply px-3 py-2 rounded-md text-sm font-medium text-gray-500 hover:text-gray-700 dark:text-gray-300 dark:hover:text-white transition-colors;
            }
            .nav-link.active {
                @apply text-facebook bg-gray-100 dark:bg-gray-700;
            }
            .nav-link-mobile {
                @apply p-3 text-gray-500 hover:text-facebook dark:text-gray-300 dark:hover:text-facebook transition-colors;
            }
            .nav-link-mobile.active {
                @apply text-facebook;
            }
        `;
        document.head.appendChild(style);

        // 初始化應用程式
        renderPosts();
        renderNotifications();
    </script>
</body>

</html>
